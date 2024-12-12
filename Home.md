Welcome to the "True Original Copy" (TOC) wiki!

*TOC* began life as a prototype to test out various modern software technologies 
for learning and experimentation. In the beginning, it was a testbed for 
[Docker][docker] image creation and application definition using 
[Docker Compose][docker-compose]. Experiments with multi-process Docker images 
using the lightweight [s6 process supervisor][s6-overlay] and 
[supervisord][supervisord] were part of the development process.

Next, a [Vagrant][vagrant]-based [Infrastructure-as-Code (IaC)][iac] definition 
to simulate a local and remote site network with [VirtualBox][vbox] 
virtualization was produced to easily recreate a development and test 
environment for developers. This supports virtualization guests running popular
Linux distributions [CentOS Stream][centos], [Ubuntu][ubuntu] and 
[Alpine Linux][alpine].

Later, an equivalent [Terraform][terraform] configuration to replicate the same
setup for the [Amazon Web Services (AWS)][aws] was created to support 
deployment of a system mock-up to the public cloud infrastructure. 

Subsequently, a web frontend built on [React framework][react], 
[ECMAScript][es] and [Material Design for Bootstrap (MDB)][mdb] was developed. 
Screenshots of this UI mockup can be seen in the [User Guide](3.0-User-Guide).

[[assets/images/05-toc-progress.png|alt=TOC UI mockup]]
*Fig. 1: UI mockup screenshot of TOC*

A [Go][golang]-based backend API accompanies the React-based web frontend. This
forms the basis for experimenting with [Swagger][swagger] and 
[OpenAPI][openapi] for RESTful API development, which are used to generate the 
server's skeleton stub.

Today, *the work is not yet finished* and it remains non-functional; TOC 
remains a mock-up UI prototype with unfinished backend API services.

To learn the use cases, see the [User Guide](3.0-User-Guide).

To find out how to build and deploy TOC, consult the 
[Developer Guide](2.0-Developer-Guide).

[docker]: https://www.docker.com/community/open-source/
[docker-compose]: https://docs.docker.com/compose/
[s6-overlay]: https://skarnet.org/software/s6/
[supervisord]: http://supervisord.org/
[vagrant]: https://www.vagrantup.com/
[iac]: https://en.wikipedia.org/wiki/Infrastructure_as_code
[vbox]: https://www.virtualbox.org/
[centos]: https://www.centos.org/centos-stream/
[ubuntu]: https://ubuntu.com/
[alpine]: https://alpinelinux.org/
[terraform]: https://www.terraform.io/
[aws]: https://aws.amazon.com/
[react]: https://react.dev/
[es]: https://ecma-international.org/publications-and-standards/standards/ecma-262/
[mdb]: https://mdbootstrap.com/
[golang]: https://go.dev/
[swagger]: https://swagger.io/
[openapi]: https://www.openapis.org/
