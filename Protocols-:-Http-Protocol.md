## Overview

Simple http connection protocol. Nothing special about it.

## SpringBoot Based Module Configuration

To enable this protocol just add `lpp-protocol-http-starter` dependency to your build configuration or classpath.

## Protocol Configuration

At the moment the protocol does not provide any valuable configuration settings. 

## Usage Example

```java

    public void printExampleCom(ProtocolGateway protocolGateway) {
        String content = protocolGateway.session(HttpProtocol.class)
            .getObject("http://example.com", String.class));
        System.out.println(content);
    }

```