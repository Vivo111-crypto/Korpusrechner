# ZeitenRechner auf einem iPhone einrichten

Das ZIP `ZeitenRechner-iPhone-Setup` enthält das Flutter-Projekt mit dem
generierten iOS-Ordner. Für den Build und die Installation auf einem iPhone
werden ein Mac, Flutter und Xcode benötigt.

1. ZIP entpacken und den Projektordner im Terminal öffnen.
2. `flutter pub get` ausführen.
3. `open ios/Runner.xcworkspace` ausführen.
4. In Xcode unter **Signing & Capabilities** ein eigenes eindeutiges
   **Bundle Identifier** und ein persönliches **Team** auswählen.
5. Ein iPhone verbinden, es als Zielgerät auswählen und in Xcode **Run** drücken.

Das Setup-Archiv enthält noch keine installierbare iOS-App und keine Signatur.
Xcode muss die App mit dem eigenen Apple-Konto signieren. Für eine
Veröffentlichung im App Store ist eine kostenpflichtige
Apple-Developer-Mitgliedschaft erforderlich.
