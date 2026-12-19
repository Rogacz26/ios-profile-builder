iOS Profile Builder – MVP

Uruchomienie na iPhonie:
1. Rozpakuj paczkę i umieść pliki na hostingu HTTPS (np. własna strona lub statyczny hosting).
2. Otwórz adres w Safari.
3. Udostępnij -> Dodaj do ekranu początkowego.

Aplikacja generuje lokalnie pliki XML plist z payloadem DNSSettings.
MVP obsługuje presety Cloudflare Standard/Security/Family, Google i Quad9 oraz własny resolver.
Tryb podpisywania jest na razie przygotowaniem pliku źródłowego – nie generuje podpisu CMS.
Do prawdziwego podpisu potrzebny jest bezpieczny moduł CMS i certyfikat/klucz.
Nie należy umieszczać klucza prywatnego w publicznym hostingu ani w kodzie front-endu.

To prototyp. Przed wdrożeniem produkcyjnym trzeba rozszerzyć walidację schematów Apple i przetestować profile na docelowych wersjach iOS.
