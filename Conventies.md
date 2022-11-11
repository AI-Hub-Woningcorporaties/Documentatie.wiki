Hier maken we afspraken over (naam)conventies.
 
## Repositories
We onderscheiden verschillende type repositories:

 * R-package (aihub)
 * Projecten (prj_###_xxx)

## Variabele namen

Variabelen in de code, dataframes, kolommen in dataframes zoveel mogelijk in het Nederlands.

dataframes starten met df.

parameters (externe variabelen) starten met p.

## Functienamen

Functienamen in het Engels. Argumenten expliciet doorgeven, zodat we onafhankelijk van de argument volgorde zijn.

functie(arg1 = xxx, arg2 = yyy)

## Best practices

We implemeteren functies met hun volledige pad naar de packages.

Dus package::functie() bijvoorbeeld dplyr::select() of aihub::get_eenheden()
