Welcome to the UNO App wiki!

**An Android application where users can play UNO against each other in real time.**

### Use cases -
- Synchronized Gaming

### Libraries used - 
- Splash Screen
- Material Design UI
- Firebase (Auth, Storage, FireStore)
- Glide
- CircleImageView
- Navigation

### Features -
- Authentication (Login, Register, Reset password).
- Registration includes User's First name, Last name, Gender, Email, City, Password, Profile pic.
- Better UI with Material Design.
- You can create a 30 sec UNO game request for anyone to accept.
- Upon acceptation from any other user, the Game starts and the Deck is dealt.
- The cards are numbered from 0 to 9, and colored Red, Green, Yellow, and Blue. There are also 2 special cards, Skip and Draw 4.
- Each player is served 7 cards, and the remaining deck is shuffled and set aside to begin the discard pile. 
- Further game rules: https://en.wikipedia.org/wiki/Uno_(card_game)
- If either user's deck gets empty, the winner is announced and the game is ended.
- If either user leaves the Room in between, the game is ended and no winner is announced.

### Database design -
#### _Using Firebase_
- 2 Collections - (**Profiles, Game**)

- Profiles contains all of the User information including the Photo Reference of User's profile pic which links it to the unique Firebase storage file.
> Data fields - firstname (string), lastname (string), email (string), city (string), gender (string), photoref (string/null)
- Game contains all of the Active Game information including the Decks.
