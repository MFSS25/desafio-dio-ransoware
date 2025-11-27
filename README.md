# desafio-dio-ransoware
# Simulações Seguras: Ransomware e Keylogger 

## Objetivo
Demonstrar — de forma segura — como comportamentos típicos de ransomware e keyloggers aparecem em logs e tráfego, e como detectá-los e mitigá-los.

## Estrutura do repositório
/safe-malware-lab
├─ README.md
├─ /docs
│  ├─ lab-setup.md
│  ├─ detection-and-mitigation.md
│  ├─ ethics-and-legal.md
├─ /simulations
│  ├─ ransomware_simulation/        
│  │   ├─ instructions.md
│  │   └─ test_files/               
│  ├─ keylogger_simulation/
│  │   ├─ instructions.md
│  │   └─ simulated_input/         
├─ /rules
│  ├─ sigma/suspicious-powershell.yml
│  ├─ yara/possible-ransomware.yar
│  └─ sysmon/sysmon-config.xml
├─ /images
└─ LICENSE


