Pulse Manager connects to [Lime Survey](https://www.limesurvey.org/) via its [Remote Control API](https://manual.limesurvey.org/RemoteControl_2_API). It copies a base survey for each new user and provides a summary report by question category.

Pulse manager is built with [Django](https://www.djangoproject.com/) and [Cooke Cutter v2.0.2](https://cookiecutter-django.readthedocs.io/en/stable/). As of this writing, the CC master does not deploy correctly via [Docker](https://www.docker.com/). And Docker is the only supported deployment method of CC to AWS.

