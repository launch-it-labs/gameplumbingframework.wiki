This table explains how to configure future deploys.

| Field                                | Description                                                  |
| ------------------------------------ | ------------------------------------------------------------ |
| Region                               | Allows you to choose the AWS region you want your stack to run in. |
| Stack Name                           | Any Unique name for this stack. For example, it could be your game name concatenated with the developer name. |
| Use DNS                              | Whether or not to use a Domain Name Server for the api. If you have one, use it. |
| Choose Domain                        | If you clicked "Use DNS" you will have to specify a domain.  |
| Subdomain                            | If you clicked "Use DNS" you will have to specify a sub-domain. |
| Choose Cert                          | If you clicked "Use DNS" you will have to specify a certificate. |
| Advanced-vCpu                        | Fargate vCpu setting. Learn more here https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-optimize-cpu.html |
| Advanced- memory                     | Fargate memory setting. Learn more here https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html |
| Advanced - Clearable               | Whether it should be possible to clear the backend externally.  Not recommended for production |
| Advanced - Enable REST               | You can create REST endpoints using GPF.  The port used for these calls does not accept public traffic by default.  Enabling REST will allow public traffic to hit REST endpoints you build into your ServerObjects. |
| Advanced - Enable QUIC               | Whether the backend should support Quic traffic.  Unity does not support Quic but if you use a current .NET Core on the client, this will lower latency |
| Advanced - Clear storage on deploy   | Whether the server should clear all data on deployment. This can be save a little time on development environments and prevent chasing bugs that wont ever exist in production environments. This might even be ok for Alpha releases if players understand their accounts will be wiped time to time, but never a completely live game. |
| Advanced - Send Exceptions to client | Whether the server should send exceptions to the client. This is helpful for debugging but turning this setting on in prod will result in a security vulnerability. |
| Server Log Level                     | What level the server should log at.                         |
| Limit AuthServers                    | Configure which Auth servers to include on the server.       |
| Environment Variables                | Configure environment variables that ServerObjects will have access to. |