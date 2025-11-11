# Role: rancher_ecr_script

## Descrizione

Questo ruolo Ansible esegue il deploy dello script `ecr_refresh_token.sh` sul nodo master di Rancher. Lo script è utilizzato per aggiornare i secret Docker Registry di Kubernetes necessari per l'accesso ad Amazon ECR (Elastic Container Registry).

## Funzionalità

- Copia lo script parametrizzato `ecr_refresh_token.sh` in `/home/ubuntu/` sul nodo master
- Imposta i permessi corretti (eseguibile, owner ubuntu)
- Verifica il deployment dello script

## Variabili Richieste

Le seguenti variabili devono essere definite in `group_vars/all.yml`:

```yaml
# Path al file kubeconfig sul nodo Rancher
ecr_kubeconfig_path: "/home/ubuntu/sintesi-svil.yaml"

# Nome account AWS (etichetta descrittiva)
ecr_aws_account_name: "rancher_ecr_r"

# Credenziali AWS per l'accesso ad ECR
ecr_aws_access_key_id: "AKIA..."
ecr_aws_secret_access_key: "..."

# Regione AWS dove è ospitato ECR
ecr_aws_region: "eu-south-1"

# ID numerico account AWS
ecr_aws_account_id: "123456789012"

# Nome del secret Kubernetes da creare/aggiornare
ecr_secret_name: "aws-ecr-secret"

# Email da associare al secret Docker Registry
ecr_docker_email: "your-email@example.com"
```

## Utilizzo dello Script

Una volta deployato, lo script può essere eseguito sul nodo master con:

```bash
/home/ubuntu/ecr_refresh_token.sh <namespace>
```

Dove `<namespace>` è il namespace Kubernetes in cui creare/aggiornare il secret ECR.

### Esempio

```bash
# Crea/aggiorna il secret ECR nel namespace 'production'
/home/ubuntu/ecr_refresh_token.sh production
```

## Esecuzione del Playbook

```bash
# Esegui tutti i play incluso il deploy dello script ECR
ansible-playbook site.yml

# Esegui solo il deploy dello script ECR
ansible-playbook site.yml --tags ecr_script
```

## Cosa Fa lo Script

1. **Configura le variabili d'ambiente** con le credenziali AWS e il path del kubeconfig
2. **Verifica il parametro** namespace (obbligatorio)
3. **Elimina il secret esistente** (se presente) nel namespace specificato
4. **Crea un nuovo secret** docker-registry con le credenziali ECR aggiornate
5. Usa `aws ecr get-login-password` per ottenere il token di accesso temporaneo

## Note di Sicurezza

⚠️ **IMPORTANTE**: Le credenziali AWS sono attualmente archiviate in chiaro in `group_vars/all.yml`.

Per un ambiente di produzione si raccomanda di:
- Usare **Ansible Vault** per cifrare le variabili sensibili:
  ```bash
  ansible-vault encrypt group_vars/all.yml
  ```
- Oppure usare **variabili d'ambiente**:
  ```yaml
  ecr_aws_access_key_id: "{{ lookup('env', 'ECR_AWS_ACCESS_KEY') }}"
  ```

## Dipendenze

- AWS CLI (`aws`) deve essere installato sul nodo master
- kubectl deve essere presente in `/usr/local/bin/kubectl`
- Il file kubeconfig specificato deve esistere e avere i permessi corretti

## Struttura del Role

```
rancher_ecr_script/
├── README.md                          # Questa documentazione
├── tasks/
│   └── main.yml                       # Task Ansible per il deploy
└── templates/
    └── ecr_refresh_token.sh.j2        # Template Jinja2 dello script
```

## Idempotenza

Il ruolo è idempotente: può essere eseguito più volte senza effetti collaterali. Lo script verrà sovrascritto solo se ci sono modifiche.

## Troubleshooting

### Script non eseguibile
```bash
chmod +x /home/ubuntu/ecr_refresh_token.sh
```

### Errore "kubectl: command not found"
Verificare che kubectl sia installato in `/usr/local/bin/kubectl`

### Errore AWS authentication
Verificare che le credenziali AWS siano corrette e che l'account abbia i permessi necessari per ECR
