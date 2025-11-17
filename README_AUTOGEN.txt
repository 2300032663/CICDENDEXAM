HMS Final Ansible Deployment Package
===================================

Backend detection summary:
- Detected backend type: java-maven
- Suggested backend start file: unknown
- Suggested backend port: 8080

What I changed:
- Injected frontend and backend source into the sample Ansible template under 'src/'
- Generated Dockerfile for backend at src/backend/Dockerfile
- Generated Dockerfile for frontend at src/frontend/Dockerfile

How to use:
1. Edit inventory and variables in the sample template as needed (e.g., set backend host IP).
2. Ensure Ansible collections installed:
   ansible-galaxy collection install community.docker kubernetes.core
3. From the final package root, run the playbook provided by the sample template, for example:
   ansible-playbook -i inventory deploy.yml -e "image_tag=latest"
   (Adjust the playbook name/path according to the template's README)

Notes:
- If backend type is 'unknown', please open src/backend/Dockerfile and adapt it.
- If your backend requires environment variables or DB connections, set them in group_vars or inventory.