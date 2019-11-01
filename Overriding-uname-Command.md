For some highly secure, hardened environments the uname command on Linux may be configured to display garbage instead of the intended output. When this occurs, the SessionSensor will fail and produce an error similar to the following.

    CTJTP0425E For newOs, the following operating system is not supported: [1:34m50875ghjlkhfjbsdnaskfhvkhkue taddm@host123 (RSA)]

The SessionSensor uses the uname command to identify the target platform to ensure that it is supported before proceeding. So, the output of the uname command is critical for TADDM discovery and we need to override the uname command to print an expected value.

## Configuring SSHD for PermitUserEnvironment
The first step to overriding the uname command is to configure SSHD on the target hosts to permit the user to set environment variables, specifically PATH. As root, open the sshd_config file (/etc/ssh/sshd_config on Ubuntu) and add the following, where _taddm_ is the service account used for discovery.

    Match User taddm
        PermitUserEnvironment PATH

