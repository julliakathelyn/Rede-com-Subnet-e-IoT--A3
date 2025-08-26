# Avaliação A3 - Ambientes Computacionais e Conectividade  

## 🎯 Objetivo do Trabalho  
Desenvolver um **cenário de simulação de redes** utilizando o **Cisco Packet Tracer**, aplicando:  
- Técnicas de **Subnetting** e endereçamento IPv4  
- Configuração de **Máscara de Rede**  
- **Interação em ambiente IoT residencial**  
- Integração com **rede celular 3G/4G**  
- Testes de conectividade com **ping** e **traceroute**  

---

## 🛠️ Ferramentas Utilizadas  
- [Cisco Packet Tracer](https://www.netacad.com/pt-br/courses/packet-tracer)  
- Servidor DHCP e DNS simulados  
- Dispositivos IoT (sensores, atuadores, tablet, smartphone)  

---

## 🏠 Parte Residencial IoT  
Foram adicionados **2 dispositivos IoT** na cozinha, visando prevenção de incêndio:  
- **Monitor de Incêndio** → Detecta fogo e ativa o status de alerta.  
- **Dispositivo de Combate a Incêndio** → Ativado quando o monitor detecta fogo; abre a porta e liga o sistema de ventilação.  

### 🔧 Regras Criadas:  
- **Monitor de Incêndio:**  
  - Se detectar fogo → Status = Verdadeiro → Ativa o dispositivo de combate.  
  - Se não detectar fogo → Status = Falso → Nada é ativado.  
- **Dispositivo de Combate a Incêndio:**  
  - Se ativo → Porta abre + ventilador desliga.  
  - Se inativo → Ventilador ligado no nível alto.  

---

## 🌐 Subnetting  
Foi criada uma subdivisão de rede com máscara **/26 (255.255.255.192)**, gerando **4 sub-redes** de 62 hosts válidos cada.  

| Sub-rede         | Primeiro Endereço | Último Endereço | Broadcast     |
|------------------|------------------|----------------|---------------|
| 192.168.5.0/26   | 192.168.5.1      | 192.168.5.62   | 192.168.5.63  |
| 192.168.5.64/26  | 192.168.5.65     | 192.168.5.126  | 192.168.5.127 |
| 192.168.5.128/26 | 192.168.5.129    | 192.168.5.190  | 192.168.5.191 |
| 192.168.5.192/26 | 192.168.5.193    | 192.168.5.254  | 192.168.5.255 |

📍 Exemplos de configuração:  
- **PC1 →** IPv4: `192.168.5.1`  
- **PC2 →** IPv4: `192.168.5.2`  

---

## 📲 Integração com 3G/4G  
- Foram inseridos **2 smartphones adicionais** conectados à rede celular.  
- Testes de **ping** entre os dispositivos mostraram **comunicação bem-sucedida**.  

---

✅ Testes Realizados

Pings: Todos os hosts responderam corretamente.

Traceroutes: Realizados com sucesso entre sub-redes e LAN.

Conectividade IoT: Monitor e combate a incêndio funcionando conforme regras criadas.

Celulares 3G/4G: Comunicação bem-sucedida entre dispositivos.

---

