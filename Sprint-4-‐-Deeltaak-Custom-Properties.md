## Custom Properties

In de Living Styleguide wordt veel gebruik gemaakt van dezelfde kleuren. Om elke keer deze kleuren te herhalen bij elk element is veel werk, en dubbel werk. Het kan namelijk ook in 1 keer aan de hand van Custom Properties (CP). Dit wil zeggen dat, je een variable maakt met de gebruikte kleur, die je telkens kunt hergebruiken.

In de volgende screenshot is te zien hoe ik mijn variabelen heb opgezet voor de Living Styleguide. Hierbij heb ik al een aantal kleine comments gezet die uitleggen waarom ik deze CP gebruik, maar die zal ik nog even verder toelichten.

![image](https://github.com/TygoWolven/look-and-feel-custom-properties/assets/144010858/cb2ca246-e336-4982-b9a6-86bc816ac3f5)

## Kleuren

Elke huisstijl heeft zijn eigen kleurenpalet, waarvan de kleuren vaak terugkomen. Mocht je een kleur van je huisstijl willen veranderen, hoef je met CP maar 1 regel code aan te passen. De CP zal dan automatisch alle variabelen door je css-bestanden aanpassen naar die kleur. Dit kan je veel tijd en werk schelen als je vanaf het begin al gebruik maakt van Custom Properties.

![image](https://github.com/TygoWolven/look-and-feel-custom-properties/assets/144010858/8928e141-b182-43a4-bb01-99ba135c81a1)

## Randen

In Custom Properties kun je vrijwel alles qua code verwerken. De variabele vervangt namelijk gewoon de code die je normaalgesproken zou gebruiken. Zo kun je dus ook borders als variabele gebruiken. In dit geval geef ik de CP een naam, die ik vervolgens allemaal code mee geef om de border te definiëren. 

![image](https://github.com/TygoWolven/look-and-feel-custom-properties/assets/144010858/f7fb7cd1-cd2e-4bc8-a8dc-f0b648126c5f)


## Typografie

Als laatste heb ik voor de typografie een aantal Custom Properties opgesteld. Over het algemeen heb je voor typografie geen CP nodig, tenzij je met veel verschillende elementen werkt die allemaal dezelfde font nodig hebben. Bij fonts is het altijd handig om een fallback-font te hebben. Dit kun je zien als een reserve-font. Stel dat het apparaat de eerste font niet kan laden, probeert hij de tweede, en dan de derde enzovoorts, totdat het apparaat een font heeft gevonden die hij wel kan laden.

![image](https://github.com/TygoWolven/look-and-feel-custom-properties/assets/144010858/44d8b203-6505-405a-a2d0-4fe0c6f85596)
