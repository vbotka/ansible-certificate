# certificate

[![Build Status](https://app.travis-ci.com/vbotka/ansible-certificate.svg?branch=master)](https://app.travis-ci.com/vbotka/ansible-certificate)
[![GitHub tag](https://img.shields.io/github/v/tag/vbotka/ansible-certificate)](https://github.com/vbotka/ansible-certificate/tags)

This role is included in the collection [vbotka.freebsd](https://galaxy.ansible.com/ui/repo/published/vbotka/freebsd/) as [vbotka.freebsd.certificate](https://galaxy.ansible.com/ui/repo/published/vbotka/freebsd/content/role/certificate/).

[Ansible role](https://galaxy.ansible.com/vbotka/certificate/) to manage SSL certificates.


## Tested providers

- Tested: `selfsigned`
- Not tested yet: `acme`, `entrust`, `ownca`


## Requirements and dependencies

### Collections

- [community.crypto](https://galaxy.ansible.com/community/crypto)
- [community.general](https://galaxy.ansible.com/community/general)

### Roles

- [ansible_lib](https://galaxy.ansible.com/vbotka/ansible_lib) — library of Ansible tasks.

### Packages

- [cryptography](https://cryptography.io/en/latest/)
- [openssl](https://www.openssl.org/)
- [acme-tiny](https://pypi.org/project/acme-tiny/)


## Role Variables

- See default variables in `defaults/main.yml`.
- See OS-specific variables in `vars/defaults/*`.
- See examples in `vars/*.yml.sample`.

### `freebsd_flavors_enable` (default: `false`)

This variable enables the flavors stored in `freebsd_flavors`. By default,
flavors are disabled. This means that the default flavors from `/etc/make.conf`
will be installed. Enable this variable only when
`freebsd_install_method=packages`. Ports won't recognize the flavors and the
installation will fail. See the variables `certificate_packages` and
`certificate_packages2` in `vars/defaults/FreeBSD.yml`. There, the naming of the
package `acme-tiny` and the port `security/py-acme-tiny` is inconsistent. Adjust
the names to match the current status of the ports collection and packages. Put
your changes into `vars/FreeBSD.yml`, if necessary.

### `certificate_sanity_packages` (default: `true`)

This variable enables testing of the installed packages. By default, the flavor
`certificate_python_version` is required. It defaults to the value of
`ansible_python_version`.


## Workflow

- Install the role and required dependencies.

- Create the playbook `playbook.yml`:

  ```yaml
  - hosts: srv.example.com
    roles:
      - vbotka.certificate
  ```

- Display help:

  ```bash
  ansible-playbook playbook.yml
  ```

- Run setup tasks:

  ```bash
  ansible-playbook playbook.yml -t certificate_debug -e certificate_debug=true
  ansible-playbook playbook.yml -t certificate_pkg -e certificate_install=true
  ansible-playbook playbook.yml -t certificate_sanity -e al_debug=true
  ansible-playbook playbook.yml -t certificate_dirs
  ```

- Optionally, generate self-signed OpenSSL certificates using the `openssl`
  command:

  ```bash
  ansible-playbook playbook.yml -t certificate_command
  ```

- Optionally, generate private keys, CSRs, and certificates step by step:

  ```bash
  ansible-playbook playbook.yml -t certificate_openssl_privatekey
  ansible-playbook playbook.yml -t certificate_openssl_csr
  ansible-playbook playbook.yml -t certificate_openssl_certificate
  ```

- Optionally, generate private keys, CSRs, and certificates in one step:

  ```bash
  ansible-playbook playbook.yml -t certificate_openssl
  ```

- Optionally, display information for OpenSSL private keys, CSRs, and
  certificates:

  ```bash
  ansible-playbook playbook.yml -t certificate_openssl_privatekey_info
  ansible-playbook playbook.yml -t certificate_openssl_csr_info
  ansible-playbook playbook.yml -t certificate_openssl_certificate_info
  ```

- Optionally, display the status of OpenSSL private key, CSR, and certificate
  files:

  ```bash
  ansible-playbook playbook.yml -t certificate_openssl_stat
  ```


## References

- [PKCS#10 certificate request and certificate generating utility](https://docs.openssl.org/master/man1/openssl-req/)
- [SSL and TLS Deployment Best Practices](https://github.com/ssllabs/research/wiki/SSL-and-TLS-Deployment-Best-Practices)
- [SSL Best Practices: A Quick and Dirty Guide](https://www.ssl.com/guide/ssl-best-practices-a-quick-and-dirty-guide/)
- [ACME Protocol Updates](https://letsencrypt.org/docs/acme-protocol-updates/)
- [ACME RFC 8555: 8. Identifier Validation Challenges](https://datatracker.ietf.org/doc/html/rfc8555#section-8)
- [RFC 8737 ACME-TLS-ALPN](https://datatracker.ietf.org/doc/html/rfc8737)
- [Flavors - FreeBSD Porter's Handbook](https://docs.freebsd.org/en/books/porters-handbook/flavors/)


## License

[![license](https://img.shields.io/badge/license-BSD-red.svg)](https://docs.freebsd.org/en/articles/bsdl-gpl/)

## Author Information

[Vladimir Botka](https://botka.info)
