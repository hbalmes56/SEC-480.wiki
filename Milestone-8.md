# Milestone 8

In this lab you will automate the deployment and provisioning of a SIEM environment using 480-utils and Ansible. This is an open-ended project in regards to your approach and SIEM choice - this will require some extensive research!

***

## Files Used

<img width="379" height="122" alt="image" src="https://github.com/user-attachments/assets/e836ee32-9d5f-451e-ab69-b8f44cdbbb92" />


- `splunk.yml` — inventory w/ two host groups + per-group `ansible_user`
- `splunk-server-playbook.yaml` — installs splunk enterprise, seeds admin creds, enables receiver, registers systemd
- `splunk-forwarder-rocky-playbook.yaml` — installs UF on rocky w/ dnf, ships `/var/log/messages` + `/var/log/secure` to splunk-server

---

- cloned a new vm `splunk-server` w/ `basevms2.ps1` from the ubuntu base 
- bumped ram to 4gb (splunk minimum) and moved nic to `BlueNet` 
- powered on, grabbed dhcp ip `10.0.5.80` from vyos 
- ran `splunk-server-playbook.yaml` → splunk installed and started 
- ran `splunk-forwarder-rocky-playbook.yaml` → forwarder installed and shipping 
- opened `http://10.0.5.80:8000`, logged in as admin, ran `index=main host=rocky-1`, events were flowing 

### playbook run

<img width="621" height="240" alt="image" src="https://github.com/user-attachments/assets/a598d84c-b8df-4c49-9996-60f69b43c7a7" />

### forwarder playbook run

<img width="620" height="185" alt="image" src="https://github.com/user-attachments/assets/81a0b55e-f36f-4c74-8698-494128a4c536" />

***

- ssh auth failed on first ansible run
- the base vm doesn't have NOPASSWD sudo set up for hadley. ansible tried to escalate and just hung at the sudo prompt. fix: ssh in once and seed `/etc/sudoers.d/480` manually before re-running the playbook.
- `splunk enable boot-start` failed bc splunk was running
- splunk's CLI refuses to register the systemd unit while splunkd is up. error: *"splunk is currently running, please stop it before running enable/disable boot-start"*. patched the playbook to stop splunk between first-run init and boot-start registration. annoying but makes sense once u see it.

<img width="624" height="222" alt="image" src="https://github.com/user-attachments/assets/d90ff049-3c2c-4aad-95c9-53d02df2e6f2" />

- ubuntu-1 wouldn't grab a dhcp lease after nic swap
- splunk web search refused to run: "minimum free disk space (5000MB) reached"
- the cloned ubuntu base didn't have a huge disk and splunk eats into it fast. quick fix for the demo: lowered the threshold by appending to `server.conf`:

## verifying events flow

force fresh events on the forwarder host:

```bash
ssh deployer@10.0.5.10 'logger "milestone-8 demo event"; sudo -k; sudo whoami'
```

`logger` writes to `/var/log/messages`, `sudo` writes to `/var/log/secure`. both show up in splunk within ~10 sec under `index=main host=rocky-1`. ✅

***

## splunk

- login

<img width="622" height="372" alt="image" src="https://github.com/user-attachments/assets/32f6e764-33c0-4962-94de-c13c4df6e8fa" />

- dashboard

<img width="621" height="385" alt="image" src="https://github.com/user-attachments/assets/ca02f303-5506-4dd1-a908-b19c0eae77d1" />

## events flowing from rocky-1

<img width="621" height="324" alt="image" src="https://github.com/user-attachments/assets/00cd77e6-70d7-4caa-a998-fc366ec3af84" />

***

### END OF LAB