# Milestone 6 - Part 2 - Vyos Provisioning with Ansible

This is a continuation of our exploration into Ansible. We’ll be exploring how to drop a vyos configuration with Ansible on a newly deployed VM. In the last lab we cloned your Vyos firewall into a new box for your  blue network. This box should still be untouched! We’re going to explore how to get it configured for your blue network purely with Ansible.

***

## Vyos Configurations

* Verify that blue-2-fw is on the right network

<img width="760" height="90" alt="image" src="https://github.com/user-attachments/assets/6facfca1-ab8a-4c84-a6db-238219ce6719" />

* Set temporary IP addresses

<img width="310" height="264" alt="image" src="https://github.com/user-attachments/assets/1bab381c-8963-4a5b-a993-012273557cf5" />

* Take a pre-ansible snapshot

<img width="478" height="344" alt="image" src="https://github.com/user-attachments/assets/8d0bd1e5-5388-40d1-a297-46838816d12c" />

* Create config.boot.j2 with details for blue-2-fw

<img width="470" height="513" alt="image" src="https://github.com/user-attachments/assets/7d2aa400-8a35-4045-97e2-52bba9f3f9c9" />

* Set variables in an ansible playbook

<img width="537" height="482" alt="image" src="https://github.com/user-attachments/assets/723a443f-6172-44d4-85ab-2893ebb22887" />

* Run the ansible playbook

<img width="574" height="385" alt="image" src="https://github.com/user-attachments/assets/3c648672-7ea8-4fba-870b-3360d19706b3" />

* Verify on blue-2-fw

<img width="340" height="339" alt="image" src="https://github.com/user-attachments/assets/8fe6dbdc-b75c-474a-9fd3-3fb62cf18acb" />

***

### END OF LAB