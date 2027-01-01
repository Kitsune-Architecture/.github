# Contribuir · Contributing

**Español** · [English](#english)

Esta guía vale para todos los repositorios de Kitsune Architecture.

**Qué se puede proponer y cómo se cambia la especificación** está en la
[guía de `kitsune-architecture`](https://github.com/Kitsune-Architecture/kitsune-architecture/blob/main/CONTRIBUTING.md).
Un cambio en un ejemplo, en la herramienta o en el agente se propone en su propio repositorio, con un
*pull request* que pasa sus comprobaciones.

## Firmar los commits

**Cada commit de una contribución lleva la firma de la persona que lo envía.** Con ella certifica el
[Developer Certificate of Origin 1.1](https://developercertificate.org/) (DCO): que escribió ese trabajo, o
tiene derecho a enviarlo, y que lo entrega con la licencia del repositorio, la [AGPL-3.0](LICENSE).
No hay que firmar ningún otro documento, y cada persona conserva los derechos de lo que escribió.

La firma es una línea al final del mensaje, que git añade con `-s`:

```sh
git commit -s -m "Fix a broken link"
```

```text
Signed-off-by: Ana López <ana@example.com>
```

- **El nombre y el correo son los de quien hizo el commit**, y quedan públicos en el historial. Para no
  mostrar el correo, vale la dirección `noreply` que da GitHub.
- **Si falta en algún commit**, se firma la rama entera y se vuelve a subir:

  ```sh
  git rebase --signoff origin/main
  git push --force-with-lease
  ```

- **Una comprobación lo mira en cada *pull request***. Los commits de fusión no la necesitan, ni el
  trabajo de quien mantiene Kitsune, que ya tiene los derechos.

## Si ayudó un agente

Se puede contribuir con la ayuda de un agente de inteligencia artificial, con tres condiciones:

- **Un agente nunca firma.** Solo una persona puede certificar el DCO. El agente no escribe
  `Signed-off-by`, ni con su nombre ni con el de la persona.
- **La persona revisa todo lo que envía, lo entiende, lo firma y responde por ello.**
- **Se dice en el commit que un agente ayudó**, con una línea `Co-Authored-By` o `Assisted-by`.

---

## English

This guide holds for every repository of Kitsune Architecture.

**What can be proposed, and how the specification is changed**, is in the
[guide of `kitsune-architecture`](https://github.com/Kitsune-Architecture/kitsune-architecture/blob/main/CONTRIBUTING.md#english).
A change to an example, to the tool or to the agent is proposed in its own repository, with a pull
request that passes its checks.

### Sign off the commits

**Every commit of a contribution is signed off by the person who sends it.** With it, they certify the
[Developer Certificate of Origin 1.1](https://developercertificate.org/) (DCO): that they wrote that work,
or have the right to send it, and that they give it under the license of the repository, the
[AGPL-3.0](LICENSE). There is no other document to sign, and each person keeps the rights to what they
wrote.

The sign-off is a line at the end of the message, which git adds with `-s`:

```sh
git commit -s -m "Fix a broken link"
```

```text
Signed-off-by: Ana López <ana@example.com>
```

- **The name and the email are those of whoever made the commit**, and they stay public in the history.
  The `noreply` address GitHub gives is valid, to keep the email private.
- **If a commit lacks it**, the whole branch is signed off and pushed again:

  ```sh
  git rebase --signoff origin/main
  git push --force-with-lease
  ```

- **A check looks for it in every pull request.** Merge commits do not need it, nor does the work of
  Kitsune's maintainer, who already holds the rights.

### If an agent helped

It is possible to contribute with the help of an artificial intelligence agent, on three conditions:

- **An agent never signs off.** Only a person can certify the DCO. The agent does not write
  `Signed-off-by`, neither with its name nor with the person's.
- **The person reviews everything they send, understands it, signs it off and answers for it.**
- **The commit says that an agent helped**, with a `Co-Authored-By` or `Assisted-by` line.
