# Workspace i role / Workspace and roles

## Dane prywatne i wspólne / Personal and shared data

Profil, legitymacja prasowa i akredytacje należą do konta użytkownika. Terminarz, linki i operacje Centrum wydarzeń należą do workspace i są dostępne jego członkom.

Your profile, press card, and accreditations belong to your account. Fixtures, links, and Event Center work belong to a workspace and are shared with its members.

## Role

PressDesk obsługuje role: **owner**, **admin**, **editor**, **photographer**, **commentator** i **viewer**. Zakres dostępu zależy od zasobu i jest egzekwowany przez Supabase RLS oraz funkcje backendowe. Ukrycie przycisku w interfejsie nie nadaje ani nie odbiera uprawnień.

PressDesk supports **owner**, **admin**, **editor**, **photographer**, **commentator**, and **viewer** roles. Access depends on the resource and is enforced by Supabase RLS and backend functions. UI visibility is not an authorization boundary.

Szczegółowy opis ról znajduje się w [ROLES-AND-PERMISSIONS.md](https://github.com/akopijka/PresDessk/blob/main/docs/ROLES-AND-PERMISSIONS.md).

## Zaproszenia / Invitations

Właściciel lub administrator może zaprosić użytkownika. Zaproszenie jest przypisane do adresu e-mail i wygasa po 24 godzinach. Osoba zaproszona musi zalogować się na ten sam, potwierdzony adres.

A workspace owner or administrator can invite a user. Invitations are tied to an email address and expire after 24 hours. The invited person must sign in with that same confirmed address.

Nie publikuj tokenów zaproszeń ani adresów e-mail w dyskusjach publicznych. Jeśli dostęp nie działa, skontaktuj się z administratorem workspace i opisz problem bez danych prywatnych.