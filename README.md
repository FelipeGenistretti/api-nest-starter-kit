API NEST STARTER
- jwt valitation token implementado
- zod validation error handle pipe 
- ORM prisma configurado

como gerar as chaves jwt publicas e privadas?

JWT_PRIVATE_KEY: openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:2048
JWT_PUBLIC_KEY: openssl rsa -pubout -in private_key.pem -out public_key.pem 

converter em base64 para usá-las no .env:

JWT_PRIVATE_KEY: base64 -w 0 private_key.pem > private_key-base64.txt
JWT_PUBLIC_KEY: base64 -w 0 public_key.pem > public_key-base64.txt