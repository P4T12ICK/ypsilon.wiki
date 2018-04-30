Welcome to the ypsilon wiki!

Cuckoo in combination with VirtualBox is used to analyze the malware and test the use cases. The Cuckoo environment consists of analysis virtual machine, which will be infected by malware, and a SIEM virtual machine, which collects the logs and triggers the use cases. In the moment, only Splunk is supported as SIEM solution but supporting further SIEMs such as ELK is planned. 
Sigma is used as the generic description language for SIEM solutions. Ansible is the heart of the Ypsilon project. Ansible controls  the use case testing process consisting of the following steps:
- Generating a Splunk or ELK (planned) Use Case from the generic Sigma description language by using a Sigma converter.
- Preparing VirtualBox and Cuckoo
- Submitting a malware to Cuckoo
- Trigger the Use Case
- Revert the virtual machines to a snapshot
- Generate a report (in development)

In order to use the Ypsilon project, the following tools needs to be configured:
Ansible
Cuckoo
VirtualBox
Sigma
Splunk

Ubuntu was used as operating system for the host machine. The tools Ansible, Cuckoo, VirtualBox and Sigma are installed on the host machine. The virtual environment controlled by VirtualBox consists of an analysis virtual machine and a SIEM virtual machine. The analysis VM is a windows machine and CentOS is used for the SIEM virtual machine. I suggest to use the same operating systems to ensure the best possible compatibility. Of course other operating systems could be used with adaption of the configuration and/or the Ansible playbook. 

As already explained, the heart of the project is Ansible. Therefore a lot of configurations needs to be done in group_vars/all.yml:
- ansible_user: The user, which runs Ansible.
- ypsilon_path: The path to the ypsilon project.
- path_to_report_folder: The report folder in which the reports are stored.
- sigma_target: splunk or elk
- sigma_rule_name: The name of the sigma rule.
- sigma_rule_path: The path to the sigma rule.
- sigma_converter_path: The path to the sigma converter.
 