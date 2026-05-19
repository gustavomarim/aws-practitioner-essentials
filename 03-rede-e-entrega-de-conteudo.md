# Rede e Entrega de Conteúdo
> Domínio 3 — Tecnologia e Serviços (**34% total**)  
> Relacionados: [Computação](02-computacao.md) · [Segurança e Conformidade](07-seguranca-e-conformidade.md) · [Migração e Adoção da Nuvem](10-migracao-e-adocao-da-nuvem.md)

---

## VPC — Virtual Private Cloud

Rede virtual isolada dentro da AWS. Todo recurso roda dentro de uma VPC.

```
VPC (ex: 10.0.0.0/16)
 ├─ Subnet Pública (10.0.1.0/24) ──→ Internet Gateway ──→ Internet
 └─ Subnet Privada (10.0.2.0/24) ──→ NAT Gateway ──→ Internet (saída apenas)
```

| Componente | Função |
|-----------|--------|
| **Internet Gateway (IGW)** | Permite tráfego público da internet para a VPC |
| **NAT Gateway** | Permite instâncias privadas acessarem a internet (só saída) |
| **Virtual Private Gateway** | Endpoint VPN do lado AWS |
| **Transit Gateway** | Hub central para conectar múltiplas VPCs e redes on-premises |

---

## Segurança de Rede

| Recurso | Nível | Stateful? | Regras |
|---------|-------|-----------|--------|
| **Security Group** | Instância | ✅ Sim | Apenas ALLOW (entrada e saída) |
| **NACL** (Network ACL) | Subnet | ❌ Não | ALLOW e DENY, numeradas por ordem |

> **Prova:** Security Group = stateful (resposta automática). NACL = stateless (precisa de regra de retorno).  
> Security Group bloqueia tudo por padrão (negação implícita).

---

## Conectividade com On-Premises

| Serviço | Conexão | Criptografia | Velocidade |
|---------|---------|-------------|-----------|
| **VPN Site-to-Site** | Pela internet pública | ✅ Sim (IPSec) | Limitada |
| **AWS Direct Connect** | Linha dedicada privada | ❌ (criptografar com VPN por cima) | Alta, estável |
| **AWS PrivateLink** | Tráfego privado dentro da AWS | — | Alta |

> **Direct Connect** = mais caro, mais estável, não passa pela internet pública.  
> **VPN** = mais barato, mais rápido de configurar, usa internet pública com criptografia.

---

## DNS e Entrega de Conteúdo

### Route 53
Serviço de DNS gerenciado da AWS.
- Registro de domínios
- Políticas de roteamento:
  - **Simple** — padrão
  - **Weighted** — percentual de tráfego por destino
  - **Latency** — direciona ao endpoint mais próximo
  - **Failover** — troca para backup se primário cair
  - **Geolocation / Geoproximity** — baseado em localização do usuário

### CloudFront
CDN (Content Delivery Network) — distribui conteúdo via Edge Locations.
- Reduz latência servindo do ponto mais próximo do usuário
- Cacheia conteúdo estático (HTML, CSS, imagens, vídeos)
- Integra com S3, ELB, EC2, API Gateway
- Proteção com [WAF](07-seguranca-e-conformidade.md#aws-waf) e Shield

### Global Accelerator
Melhora disponibilidade e performance usando a rede global AWS (não é CDN).
- Usa anycast IPs estáticos para rotear tráfego
- Ideal para apps TCP/UDP que não são HTTP (games, VoIP)

> **CloudFront vs Global Accelerator:**  
> CloudFront = caching de conteúdo (HTTP).  
> Global Accelerator = performance de rede, qualquer protocolo.

---

## Outros Serviços de Rede

| Serviço | Função |
|---------|--------|
| **API Gateway** | Cria, publica e gerencia APIs REST e WebSocket em qualquer escala |
| **VPC Peering** | Conecta duas VPCs diretamente (sem sobreposição de CIDR) |
| **AWS Client VPN** | VPN para usuários remotos acessarem a VPC |
| **CloudFormation** | Infra como código (IaC) — provisiona recursos via templates YAML/JSON |
