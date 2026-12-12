# Bedrock response limits

The native transport validates the timeout before sending a request, forwards the Kujo runtime's 8 MiB response limit, and checks injected response bodies before JSON decoding. Valid replies retain the existing output shape. InvokeModel still accepts text responses, and Converses still require JSON objects.

The deterministic offline release gate passed before and after. The native suite increased from 10 to 11 passing tests. No live provider credentials were required.
