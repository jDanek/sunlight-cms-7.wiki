# HCM moduly
HCM moduly jsou jednoduché značky, jejichž prostřednictvím můžete do stránky vložit anketu, e-mailový formulář, seznam online uživatelů a podobně.

## Seznam HCM modulů
Vždy je uveden název modulu, popis, parametry a ukázka zápisu.

- první parametr je vždy název modulu
- nepovinné parametry jsou v hranatých závorkách
- některé parametry udávají, zda se má něco zobrazit/provést či nikoliv (například automaticky spustit u přehrávače nebo zobrazit perex u výpisu článků) - u těchto parametrů 1 znamená ano (zapnuto) a 0 ne (vypnuto)


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Menu</h3></th>
        <th>Slouží pro vypsání seznamu stránek.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`[limit od pořadového čísla], [limit po pořadové číslo] `<pre>

            <h4>Ukázka</h4>
              <pre>`[hcm]menu,0,10[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Anketa</h3></th>
        <th>Slouží pro zobrazení ankety.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`ID ankety<span class="sup">*</span>, [šířka ankety v pixelech] `<pre>

            <h4>Ukázka</h4>
              <pre>`[hcm]poll,150[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">*</span> ID ankety je napsáno napravo od tlačítka <q>Uložit</q> při upravování ankety


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Shoutbox</h3></th>
        <th>Slouží pro zobrazení shoutboxu.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`ID shoutboxu `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]sbox,1[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Přehrávač</h3></th>
        <th>Multimediální přehrávač. Umí přehrát soubory typu: mp3 a flv video.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`cesta k souboru*, [šířka přehrávače], [výška přehrávače], [automaticky spustit 1/0] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]player,upload/song.mp3[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">*</span> cesta k souboru relativně ke kořenovému adresáři nebo v absolutním tvaru


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Flash animace</h3></th>
        <th>Vloží flash animaci.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`cesta k swf souboru<span class="sup">*</span>, [šířka], [výška] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]flash,upload/game.swf,400[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">*</span> cesta k souboru relativně ke kořenovému adresáři nebo v absolutním tvaru


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Vyhledávání</h3></th>
        <th>Slouží pro zobrazení vyhledávacího pole (pro boxy).</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`bez parametrů `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]search[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>E-mailový formulář</h3></th>
        <th>Formulář pro odesílání e-mailových zpráv.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`e-mailová adresa (více adres oddělte středníkem), [povolit připojení přílohy 1/0], [přednastavený předmět] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]mailform,test@example.com,1,Zpráva z formuláře[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Neveřejný obsah</h3></th>
        <th>Obsah, který bude zobrazen pouze přihlášeným uživatelům.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`obsah pro přihlášené, [obsah pro nepřihlášené] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]notpublic,Jste přihlášen(a),Nejste přihlášen(a)[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Obsah podle úrovně</h3></th>
        <th>Obsah, který bude zobrazen pouze uživatelům vyhovujícím podmínce minimální úrovně.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`minimální úroveň, obsah pro vyhovující, [obsah pro nevyhovující] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]levelcontent,200,Vaše úroveň je 200 nebo více.,Vaše úroveň je méně než 200.[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Obsah podle úrovně 2</h3></th>
        <th>Obsah, který bude zobrazen pouze uživatelům s úrovní v daném rozmezí.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`minimální úroveň, maximální úroveň, obsah pro vyhovující, [obsah pro nevyhovující] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]levelcontent2,200,300,Vaše úroveň je v rozmezí 200 až 300.,Vaše úroveň není v rozmezí 200 až 300.[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Počet článků</h3></th>
        <th>Spočítá celkový počet článků (ze všech nebo pouze v určité kategorii).</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`[ID kategorie<span class="sup">*</span>] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]countart,5[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">*</span> ID kategorie je napsáno napravo od tlačítka <q>Uložit provedené změny</q> při upravování kategorie, můžete zadat více čísel kategorií oddělených pomlčkami


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Výpis článků</h3></th>
        <th>Zobrazí libovolný počet článků podle zadaných kritérií.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`typ<span class="sup">1</span>, [počet], [zobrazovat perex 0/1/2<span class="sup">2</span>], [zobrazovat info 1/0], [ID kategorie<span
                    class="sup">3</span>] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]articles,1,5[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">1</span> Typ:<br>
            <ol>
                <li>nejnovější</li>
                <li>nejčtenější</li>
                <li>nejlépe hodnocené</li>
                <li>nejčastěji hodnocené</li>
                <li>náhodné</li>
                <li>nedávno přečtené</li>
                <li>nedávno ohodnocené</li>
                <li>nedávno komentované</li>
                <li>nejvíce komentované</li>
            </ol>
            <span class="sup">2</span> Mód perexu:<br>
            <ul>
                <li> <code>`0 `<code> - nezobrazovat</li>
                <li> <code>`1 `<code> - zobrazit perex</li>
                <li> <code>`2 `<code> - zobrazit perex i obrázek</li>
            </ul>
            <p><span class="sup">3</span> ID kategorie je napsáno napravo od tlačítka <q>Uložit provedené změny</q> při upravování kategorie, více čísel je možno oddělit pomlčkami</p>


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Vypsání uživatelů</h3></th>
        <th>Vypíše určitý počet uživatelů seřazených podle zvolených kritérií.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`způsob řazení<span class="sup">*</span>, [počet], [limit délky zobrazovaných jmen] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]users,2,3[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <p><span class="sup">*</span> způsob řazení:</p>
            <ol>
                <li>nedávno zaregistrovaní</li>
                <li>nedávno aktivní</li>
                <li>podle počtu příspěvků</li>
                <li>podle průměrneho hodnocení</li>
            </ol>


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Počet uživatelů</h3></th>
        <th>Spočítá celkový počet uživatelů (všech nebo pouze v určité skupině).</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`[ID skupiny<span class="sup">*</span>] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]countusers,5[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">*</span> ID skupiny je napsáno napravo od tlačítka <q>Uložit provedené změny</q> při upravování skupiny


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Uživatelské menu</h3></th>
        <th>Slouží pro zobrazení uživatelského menu (užitečné třeba v boxu).</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`bez parametrů `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]usermenu[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Nejnovější příspěvky/komentáře</h3></th>
        <th>Vypíše nejnovější příspěvky nebo komentáře.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`[limit], [ID položek<span class="sup">1</span>], [typ položek<span class="sup">2</span>] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]recentposts,5[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">1</span> čísla položek (podle typu), ze kterých se budou vypisovat příspěvky/komentáře, více čísel je možno oddělit pomlčkami<br>
            <span class="sup">2</span> 1=sekce, 2=články, 3=knihy


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Seznam souborů</h3></th>
        <th>Zobrazí výpis souborů v daném adresáři.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`cesta k adresáři, [zobrazovat velikosti souborů 1/0] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]filelist,upload/stahnout/[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Obrázek</h3></th>
        <th>Sestaví HTML kód obrázku (atribut <em>alt</em> je vyplněn automaticky).</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`cesta k obrázku, [další parametry tagu img] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]ximg,upload/pepa.jpg[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Náhled obrázku</h3></th>
        <th>Vytvoří náhled obrázku s odkazem na originál.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`cesta k obrázku, [výška náhledu], [titulek], [skupina obrázku lightboxu] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]img,upload/obrazek.jpg,128[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Obsah souboru</h3></th>
        <th>Zobrazí obsah textového/html souboru.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`cesta k souboru `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]file,upload/text.txt[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Náhodný text nebo obrázek</h3></th>
        <th>Zobrazí libovolný počet náhodných textů (txt,htm,html) nebo obrázků ze zvoleného adresáře.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`adresář<span class="sup">1</span>, typ<span class="sup">2</span>, [počet], [výška náhledu<span
                    class="sup">3</span>] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]randomfile,upload/obrazky/,2,10,128[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">1</span> cesta k adresáři relativně ke kořenovému adresáři<br>
            <span class="sup">2</span> 1=textové soubory, 2=obrázky<br>
            <span class="sup">3</span> pouze pokud je typ nastaven na obrázky


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Pokročilý výpis souborů</h3></th>
        <th>Vypíše soubory s podporou stránkování a dalších funkcí</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`cesta k adresáři, maska souborů, řazení položek, stránkování, maska položky, [zobrazení stránk.], [kód před výpisem], [kód za výpisem] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]xlist,"upload/obrazky/", "jpg;jpeg;png;gif", 1, 0, "&lt;img src="[tag]link[/tag]" alt="[tag]name[/tag]" /&gt;"[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            Viz. <a href="upload/docs/hcm-xlist.html">podrobná dokumentace tohoto modulu</a>


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Malá galerie s automatickými náhledy</h3></th>
        <th>Zobrazí obrázky ze složky jako galerii.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`adresář<span class="sup">1</span>, [velikost náhledu<span class="sup">2</span>], [počet obrázků na stranu] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]gallery,upload/galerie/,128[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">1</span> cesta k adresáři s obrázky relativně ke kořenovému adresáři<br>
            <span class="sup">1</span> možný formát je  <code>`výška `<code> nebo  <code>`šířka-výška `<code>


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Malá galerie s vlastními náhledy</h3></th>
        <th>Zobrazí obrázky ze složky jako galerii.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`adresář<span class="sup">*</span>, [počet obrázků na stranu], [použít lightbox 1/0] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]gallery2,upload/galerie/[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <p>Zadaný adresář musí obsahovat složku <em>full</em> (v ní mají být velké originály) a složku <em>prev</em> (v ní mají být malé náhledy). Velký originál a malý nahled se musí jmenovat stejně.</p><p><span
                     class="sup">*</span> Cesta k adresáři s obrázky relativně ke kořenovému adresáři.</p>


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Obrázky z galerie</h3></th>
        <th>Zobrazí jeden nebo více obrázků z existující galerie.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`ID galerie<span class="sup">1</span>, typ<span class="sup">2</span>, [rozměr náhledu<span class="sup">3</span>], [limit] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]galimg,12,1,96[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">1</span> ID galerie (více čísel je možno oddělit pomlčkami) - je napsáno napravo od tlačítka <q>Uložit provedené změny</q> při upravování galerie<br>
            <span class="sup">2</span> 1=nejnovější, 2=náhodné<br>
            <span class="sup">3</span> možný formát je  <code>`výška `<code> nebo  <code>`šířka-výška `<code>


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Odkaz na článek</h3></th>
        <th>Automaticky vytvoří odkaz na článek.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`ID článku<span class="sup">1</span>, [text odkazu], [odkaz do nového okna 1/0] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]linkart,42,Odkaz na článek,1[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">1</span> je možné použít identifikátor článku namísto čísla ID


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Odkaz na stránku</h3></th>
        <th>Automaticky vytvoří odkaz na stránku (sekce, kategorie, kniha, atd).</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`ID stránky<span class="sup">1</span>, [text odkazu], [odkaz do nového okna 1/0] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]linkroot,42,Odkaz na stránku,1[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">1</span> je možné použít identifikátor stránky namísto čísla ID


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Popis stránky</h3></th>
        <th>Vypíše popis aktuální stránky</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`[obalit odstavcem 1/0] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]iperex[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Odkaz na profil uživatele</h3></th>
        <th>Automaticky vytvoří odkaz na profil daného uživatele.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`uživatelské jméno `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]linkuser,Root[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Sestavení kotvy</h3></th>
        <th>Automaticky sestaví kotvu (cesta#kotva) dle aktuální cesty.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`název kotvy `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]anchor,moje_kotva[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Výpis cesty</h3></th>
        <th>Vypíše absolutní cestu aktuální stránky</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`- `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]path[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>PHP skript</h3></th>
        <th>Spustí php kód nebo jej načte ze souboru. Tento modul mohou používat pouze oprávnění uživatelé.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`php kód<span class="sup">1</span>, [ze souboru<span class="sup">2</span> 1/0] `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]php,$output="Ahoj světe!";[/hcm] `<pre>

            <h4>Vysvětlivky</h4>
            <span class="sup">1</span> má-li PHP kód na místo vložení vypsat nějaký text, <strong>nepoužívejte</strong> funkce <em>echo</em> ani <em>print</em>, ale požadovaný výstup uložte do proměnné <em>$output</em>.<br>
            <span class="sup">2</span> je-li nastaveno na 1 (zapnuto), bude první parametr použit jako cesta k PHP souboru, ze kterého má být spuštěn PHP skript - spouštěnému skriptu jsou dostupné veškeré parametry uvedené navíc v proměnné <em>$_params</em> a výstup uložte také do proměnné $output nebo navraťte konstruktem <em>return</em>


        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>PHP kód se zvýrazněnou syntaxí</h3></th>
        <th>Zvýrazní výskyty php kódu v daném textu.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`PHP kód `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]phpsource,"&lt;?php $output='Ahoj světe!'; ?&gt;"[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Zdrojový kód</h3></th>
        <th>Zobrazí zdrojový kód validním způsobem (převedení speciálních znaků na entity).</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`kód `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]source,"&lt;a href='http://google.com/'&gt;Google&lt;/a&gt;"[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Smajlíci</h3></th>
        <th>V zadaném textu převede smajlíky, jako by to byl komentář.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`text `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]smileys,Toto je smajl - *1*[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>


<table class="listable">

    <tbody>
    <tr>
        <th><h3>Odkaz na e-mail</h3></th>
        <th>Vytvoří odkaz na e-mail tak, aby nebyl snadno rozpoznatelný spamboty.</th>
    </tr>

    <tr class="valign-top">
        <td colspan="2">

            <h4>Parametry</h4>
            <pre>`email `<pre>

            <h4>Ukázka</h4>
             <pre>`[hcm]mailto,pepa@example.com[/hcm] `<pre>

        </td>
    </tr>
    </tbody>
</table>
