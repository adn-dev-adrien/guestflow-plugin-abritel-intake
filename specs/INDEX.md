# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## platforms

- `abritel-mail-intake` — Abritel intake plugin fills the iCal placeholder fiche from the booking e-mail, guest relay address included. Code: `server/src/plugins/abritel-intake/intakeService.js`, `server/src/plugins/abritel-intake/mailParser.js`, `server/src/plugins/sdk/mailboxReader.js`.
