There are at least two approaches in the wiki for two-step confirmation:

[How To: Email only sign up](https://github.com/plataformatec/devise/wiki/How-To:-Email-only-sign-up) -- a simple method allowing users to sign up using only their email. They are sent a confirmation email with a link. Clicking on that link loads a webpage where they must submit a valid password before their account is marked as confirmed.

[How To: Override confirmations so users can pick their own passwords as part of confirmation activation](https://github.com/plataformatec/devise/wiki/How-To:-Override-confirmations-so-users-can-pick-their-own-passwords-as-part-of-confirmation-activation) -- a slightly more complex method that accomplishes the same thing.