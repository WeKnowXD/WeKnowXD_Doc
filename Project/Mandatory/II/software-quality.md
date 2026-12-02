# Code Quality

We have used **Codacy** for the static analysis.

## Do you agree with the findings?

A majority of the findings are errors in the legacy Python code, which we are not going to fix, as the legacy code is never used and we only kept it as a formality.

Some of the findings have been very useful, as they point out third-party repositories used in some of our `.yaml` files, and a few vulnerabilities in the database that need our attention.

Furthermore, we have found several issues regarding security risks, including MD5 and a possible SQL injection.

## Which ones did you fix?

With that being said, we have chosen to fix some of the problems and leave some out. The ones we have focused on are listed below, from highest to lowest priority:

1. `webfactory/ssh-agent`
2. Update Go version
3. Session cookie missing `Secure` flag in `api.go` line 131
4. MD5 in `password.go` line 11

## Which ones did you ignore?

We ignore the alerts coming from the legacy code, as that code is mostly a formality and does nothing in our project.

- Codacy third-party workflow in `snyk.yml` at line 21
- Snyk third-party workflow in `codacy.yml` at line 25
- Security hazard (running as root) in `Dockerfile` line 24
- SQL injection in `service.go` at line 22
- HTTP without TLS in `main.go` line 22

## Why?

For reference, these are all based on the issues that Codacy gave us.

We always want to keep our Go version up to date, since new versions can contain important fixes for potential problems or security risks.

We have also focused on security risks, such as an issue where we did not force our session cookies to **only** be sent over HTTPS. We have now added a `Secure` flag to enforce this.

Another security issue was the third-party SSH agent we used in our CD (continuous deployment) pipeline to automate deploying to our server. We are moving to a bash script instead of a third-party action, because if the third party were compromised, our data could be vulnerable as well.

For the ones we ignored there are alot of third party things we use such as codacy or snyk that is intended and isn't harmful to our project.

Several other issues that Codacy made us aware of, wasn't actual true after we did further investigation. For example it said we had an SQL Injection issue but turns out it wasn't actually SQL Injection but rather we had no LIMIT to when we queried. 
So we always double checked and made sure that the code analysis actually made sense for us to change, and if it was a legit issue it made us aware of.