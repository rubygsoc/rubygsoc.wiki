#### Abstract TLS API

Create an API for TLS clients and servers which abstractly supports multiple backend providers and isn't tied specifically to OpenSSL. At a minimum the project should provide a TLS implementation which works with Krypt's OpenSSL FFI backend. Ideally it should support one additional backend TLS provider to prove out whether the abstract API is leaky or solid.