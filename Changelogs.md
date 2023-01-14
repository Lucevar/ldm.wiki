## LDM - Context Matters

<details>
  <summary>Context Matters v1.7</summary>

* [ SleeperScript ]
-- Minor tweak to SleeperScript to prevent sleepers from forcegreeting you if they're disabled for some reason (eg scheduling mods). Suggestion by Qualia.
* [Dagoth Ur], [Sixth House], [n'wah must die]
-- Added a local sleeperOn = 1 filter to the sleeper dialogue, so they only give you the crazy talk at night like they're supposed to. Thanks to Qualia for the suggestion.
* [Requirements]
-- Replaced Imperial Cult entry (which was painfully meta-gamey) with a more flavorful alternative. Also replaced House Telvanni's entry - it wasn't as bad, but there was definitely room for improvement.
</details>

<details>
  <summary>Context Matters v1.6</summary>

### Topic Changes  
*** 
* [abolitionists]  
-- Some filtering fixes so that Hlaalu hanging around on slave-holding plantations don't talk about how they agree with abolitionists.  
-- Added unique lines for Ilmeni Dren, Orvas Dren, Vedam Dren, and Fruscia Abitius.  
-- Added new lines for various groups in Dren Plantation  
-- Added a line for the Camonna Tong  
-- Tweaked wording of many entries to avoid the we/us idiomatic usage argument.    

* [background]   
Thavere Vedrano now has a unique entry

* [Bacola Closcius]  
-- Fixed incorrect NoLore filtering that was causing NoLore NPCs in the South Wall to give an incorrect response.
-- Generic responses will no longer be available after speaking to Caius to prevent dialogue cluttering

* [Caius Cosades]  
-- Moved some entries around so that unique dialogue for rogues and thieves is more likely to show up. 

* [Dagoth Ur]   
-- Dunmer now have responses reflecting the fact that this is THEIR faith. Paupers and commoners now describe things in laymens terms rather than the very formal, savant-like descriptions they had previously, while Priests emphasise the official stance of the Temple.

* [foyada]   
-- Removed extraneous 'the'

* [little secret]  
Entries in Pelagiad and Caldera questioning how zealously the Temple has been cracking down on the Nerevarine stuff now have two versions: one for Dunmer, one for everyone else, to prevent Imperials from claiming that it's about time Nerevar showed up to boot the empire out.

* [my trade]  
Thavere Vedrano now has a unique entry

* [services]  
-- Service providers in Caldera, Molag Mar, and Dagon Fel will no longer talk about themselves in 3rd person. They each get a uniqueish line (variants on a theme, mostly). Refiltered Seyda Neen and Hla Oad's services line so no-one talks about themselves in 3rd person either.

* [Skooma]  
-- Bacola Closcius will now be less squeamish about skooma if you're in the Thieves Guild. He'll give the vanilla line if you're not.

* [Temple]  
In vanilla, members of the Temple talk about it as though they're not part of it. Fixed.

* [visiting an ashlander camp]
Refiltered entries; Ashlander scouts will now give you a warning, all of the other entries are now filtered so only non-ashlanders say them

### Misc changes
- Dorisa Darvel/Hasphat Antabolis - Dorisa now sells the books Hasphat says she does.
</details>

<details>
  <summary>Context Matters v1.5</summary>
  
  ## Context Matters v1.5
### Topic Changes  
***
* **[Greeting 9]**  
Typo in entry beginning "When you're in Gnisis...". Reported by PoodleSandwich.   
&nbsp;&nbsp;&nbsp;&nbsp; - "to have to have to put up" -> "to have to put up"

* **[specific place]**  
Hetman Abelmawia shouldn't refer to himself in 3rd person in specific places. Reported by Qualia.  
&nbsp;&nbsp;&nbsp;&nbsp; Added two new "specific place" entries for Hetman Abelmawia - one for Telvanni, one for everyone else.

* **[Venim Manor]**  
Varvur Sarethi will give the same line as the generic Redoran guards. Reported by Lucas92.  
&nbsp;&nbsp;&nbsp;&nbsp; - Adds special lines for Varvur Sarethi (before and after his rescue)  
&nbsp;&nbsp;&nbsp;&nbsp; - Adds a line for non-Redoran Guard npcs in the manor district (for npc-adding mods)  

* **[Twin Lamps]**  
Any non-Khajiit slave will give the same response to the topic, about going back home to Argonia. Reported by Knef.  
&nbsp;&nbsp;&nbsp;&nbsp; - Changes the filtering on the vanilla line to make it Argonian-only
&nbsp;&nbsp;&nbsp;&nbsp; - Adds a new, generic line for non-beast-race slaves.

* **[Crassius Curio]**  
NPCs in Curio Manor speak as though they're not standing inside it. Reported by Qualia.  
&nbsp;&nbsp;&nbsp;&nbsp; - Adds two new lines filtered for cell Vivec, Curio Manor - one for moderate disposition, one for very low disposition.  

* **[food in Morrowind]**  
Line states that bittergreen petals are toxic if eaten raw, although the first alchemical effect is positive, and the petals used by the Morag Tong required special treatment. Reported by PoodleSandwich.  
&nbsp;&nbsp;&nbsp;&nbsp; - Tweaks the line slightly to: "Bittergreen, a fast-growing plant if triggered by rain, is safe and nourishing when boiled, though it can be highly toxic if prepared incorrectly."  

### Sleepers  
***
* Makes sleepers more reactive to context by changing their script so that they only become nolored once the main quest has started; before that they'll behave like normal NPCs. Reported by Qualia. Script changes by Qualia. Other script changes forwarded from PfP v4 by Half11.  

### **Tribunal Main Quest**  
***
Karrod will give a generic, dismissive answer if asked about the Royal Guards and several other Tribunal topics, because he's not part of the Royal Guard faction and doesn't get their dialogue. Reported by Qualia.  
&nbsp;&nbsp;&nbsp;&nbsp; - Adds several new lines for Karrod  
&nbsp;&nbsp;&nbsp;&nbsp; - Script - adds the nolore variable to his script   

**[Royal Guard]**  
&nbsp;&nbsp;&nbsp;&nbsp; Adds a unique line for Karrod, filtered for Journal TR_Champion >= 80  
&nbsp;&nbsp;&nbsp;&nbsp; "I am King Helseth's personal champion. Like the rest of his Royal Guard, I protect my liege and do battle on his behalf."  
**[Helseth]**  
&nbsp;&nbsp;&nbsp;&nbsp; Adds a unique line for Karrod, filtered for Journal TR_Champion >= 80  
&nbsp;&nbsp;&nbsp;&nbsp; "I have served the King since I was a child."  
**[Talen Vandas]**  
&nbsp;&nbsp;&nbsp;&nbsp; Adds a unique line for Karrod, filtered for Journal TR_Champion >= 80  
&nbsp;&nbsp;&nbsp;&nbsp; "He met with an accident while hunting."  
**[anonymous writer]**  
&nbsp;&nbsp;&nbsp;&nbsp; Adds a unique line for Karrod, filtered for Journal TR_Champion >= 80  
&nbsp;&nbsp;&nbsp;&nbsp; "You should speak to Tienius Delitian about that, my friend."  
**[Barenziah]**  
&nbsp;&nbsp;&nbsp;&nbsp; Adds a unique line for Karrod, filtered for Journal TR_Champion >= 80  
&nbsp;&nbsp;&nbsp;&nbsp; "The Lady Barenziah is my liege's mother. She was Queen in Wayrest when I first entered King Helseth's service."  
</details>

## LDM - Choices and Consequences  
<details>
  <summary>LDM - Choices and Consequences v0.49 ALPHA</summary>
  
  ## LDM - Choices and Consequences v0.49 ALPHA
[ MISC: Death of a Tax Man]  
-- Gave Arrille a unique line that gives RPers a plausible excuse to report the death even if they're not playing particularly law-abiding characters 

[ Ahnassi ]  
-- Ahnassi will put her Flamemirror Robe on when you give it to her  
-- Fixed a line where Ahnassi referred to a female special friend as male.   

[ MQ: Telvanni Bride ]  
-- Assorted typo fixes  
-- Changed filtering on Reytha's dialogue so you can start her questline even if you haven't spoken to Sonummu. This matches vanilla dialogue that lets you ask various Telvanni about it (and I recommend doing so - the vanilla dialogue is hilarious)  
-- Gave Reytha an LDM in  
-- Set Reytha's AIWander to 0 to prevent her from wandering into tables constantly.  

* [Greeting 5]  
-- Tweaked some of Drerel Indaren's dialogue to flow better.

* [ latest rumors ]  
-- Added some variants to Surane Leoriane's latest rumor entry, acknowledging your actions around Caldera. If you get Odral Helvi arrested, she'll mention that. If you shut the Caldera mine down, she'll also mention that. Thanks to Alice for the suggestion.

[ MISC: MV_VictimRomance ]  
* [ jewels ]  
-- Added the option to tell Maurrie that you understand her perfectly, if you kissed Nels Llendo.

[ GAMA_ShatteredDreams ]  
-- Minor journal text tweak

[ Nels Llendo ]  
-- Gave Nels a new script  
-- He'll now appear next to Nelos instead of creeping behind Samia. I got annoyed at accidentally clicking her instead of him.  
-- Added three new methods of dealing with Nels: as a woman, pretend to be enthusiastic and steal his purse (if you have enough sneak skill). Unisex: With level > 10, intimidate him into not demanding anything.  

* [Greeting 5]  
-- Added a new greeting to him when he's hanging about on the road after accosting you.

* [ MV_3_Charming]  
-- Added journal entries to support the new quest paths

* [ note from Nelos ]  
-- Nels will now comment on the note.

* [ Nels Llendo ]  
-- Minor tweaks to vanilla dialogue  
-- Added unique lines for many of the characters in the Halfway.

* [ local news ]  
-- Added a new topic, local news, so I can write location/quest specific rumors without worrying about compatibility in 'latest rumors'  
-- Added a rumor about Nels Llendo, so that vanilla dialogue shows up even if you haven't met him yet

* [ thieves guild ]  
-- added some commentary to Nels; changes depending on whether the PC is a member of the guild or not.

* [ greetings 4 ]  
-- Added a bunch of unique greetings to Nels when he's hanging about in the tavern. Mostly flavour commentary, but he might give you gifts or take money off you. 

[ Telvanni: Mages Guild Monopoly ]  
-- Found a new place for Areach the sorceror to appear, as his old home in the Madach Tradehouse conflicts with HOTV/BCOM.  

## Credits  
* Caleb - suggesting that Ahnassi put on her robe  
* Remiros for the unreleased mod I based the new Nels quest choices on. 
</details>

<details>
  <summary>LDM - Choices and Consequences v0.48 ALPHA</summary>
  
  ## LDM - Choices and Consequences v0.48 ALPHA

High Level Feature Changes in 0.48  
=======================================================  
* Made Larrius Varro rumors less annoying. The quest will now only appear in your quest list if you've actually started it.
* Hisin Deep-Raed will now move to Thirsk instead of an exterior cell once you cure him, for TOTSP compatibility.
* Hisin will get some armor along the way to his new home.  
* Added new greetings to Falanu and Drerel Indaren during and after Divided by Nix Hounds, since the generic greetings don't make sense mid-quest and were simply disappointing post-quest.  
* They'll also be a bit more grateful: you'll get a disposition boost with them now. 
* Hrisskar's corpse is now activatable  
* Added a more explicit pointer to Hla Oad in the journal entry you get when you find Hrisskar's corpse
* Added Khajiiti versions of the Hla Oad dialogue talking about Hrisskar. 
* You now have the option of curing Din with a potion instead of a spell or by taking him to Gnisis Temple.
* Din will now move to Fort Darius instead of Madach Tradehouse after the quest (unless you take him to the Temple), for better compatibility with HOTV and BCOM. 
* Some tweaks to dialogue in the extended Beauty and the Bandit quest. 

===================== Fargoth's Hiding Place ===================  
* Hrisskar dead journal entry: pointer to Hla Oad to find out what happened
* Hrisskar's corpse is now activatable  
* Added Khajiit versions of the dialogue lines about Hrisskar in Hla Oad.  
* Added nolore filter to Hrisskar Flat-Foot topic entries.

==================== Town_Balmora: Larrius Varro Tells A Little Story ================  
Makes the Larrius Varro rumors slightly less annoying:
* Town_Balmora 1: Checked finished so that it doesn't open the quest in the quest list when you get this rumor.
* Town_Balmora 5: Checked finished so that it doesn't open the quest in the quest list when you get this rumor.
* Town_Balmora 10: Checked restart so that it opens the quest if you got one of the other rumors before getting this entry.
* Town_Balmora 15: Checked restart so that it opens the quest if you got one of the other rumors before getting this entry.
You can still do the quest, marking it as "Finished" only makes it so that it doesn't clutter your quest list.

==================== Ashlands: Divided by Nix Hounds ===================  
* [Greeting 5] Added a greeting to Drerel Indaren when he is following you, to prevent him giving you generic low/high disposition greetings despite having asked you for help
* [Greeting 1] Edited Drerel's greeting when Falanu is dead slightly: it is now less abrupt
* [Greeting 1] Added greetings to Falanu and Drerel once they move to the Ald Skar Inn that acknowledge that you helped them. Different lines for disposition over/under 30.  
* [Greeting 5] Added greetings to Drerel and Falanu after the quest is complete but before they move to Ald Skar.
* Drerel and Falanu will be less ungrateful now: you'll get a disposition boost for rescuing them.

==================== West Gash: The Paralysed Barbarian ====================  
* Hisin Deep-Raed will now move to Thirsk instead of an outside cell, for compatibility with TOTSP.  
* Made sure Hisin Deep-Raed moves along after his quest is complete
* Gave Hisin some extra armor when he moves to Thirsk
* Changed choices in enchant topic to say "cure this disease" rather than "cure your paralysation", as the vanilla dialogue suggests that you need to find him a cure paralysation potion instead of the correct cure disease potion.

=================== The Man Who Spoke To Slaughterfish ===============  
* Added option to cure Din with a potion 
* Changed where Din goes after curing him in the wilderness. He will now move to Fort Darius instead of Madach's Tradehouse. This will ensure compatibility with HOTV and BCOM.

Topics: [muddled], [cast that spell]  

=================== Beauty and the Bandit ====================  
* Edited some dialogue to bring action indicators more in line with vanilla style, ie *sob*, *hic* instead of <sob>, <hic>  
</details>

<details>
  <summary>LDM - Choices and Consequences v0.47 ALPHA</summary>
  
  ## LDM - Choices and Consequences v0.47 ALPHA

### Bug Fixes
* **[Imperial Legion]**: Fixed dialogue ordering issue in topic "Lugrub gro-Ogdum" that prevents the player from receiving their reward.
* **[MV_DeadTaxman: Death of a Taxman]**: Fixed bug where a guard would appear to help you kill Foryn Gilnith, even if you didn't confide your suspicions with Socucius before confronting Foryn. Now you should be able to rob Foryn in peace once you kill him.

### Seyda Neen  
* **[MS_LookOut: Fargoth's Hiding Place]**  
&nbsp;&nbsp;&nbsp;&nbsp; - Added new quest option: tell Fargoth that Hrisskar is hiring people to find his hiding spot. Events will unfold a bit differently after that - learn the truth behind the rumors of Hrisskar's financial troubles.  
&nbsp;&nbsp;&nbsp;&nbsp; - Added relevant journal entries + scripts  
&nbsp;&nbsp;&nbsp;&nbsp; - Some new dialogue lines for Seyda Neen NPCs about [Fargoth's Hiding Place], [someone in particular], and [latest rumors]  
&nbsp;&nbsp;&nbsp;&nbsp; - Added dialogue to NPCs in Hla Oad about [Hrisskar Flat-Foot] if you take the new quest option.  
* **[MV_DeadTaxMan: Death of a Taxman]**  
&nbsp;&nbsp;&nbsp;&nbsp; - Some new dialogue lines for Seyda Neen NPCs (Fargoth, Census and Excise officials) about [murder of Processus Vitellius]

</details>


## LDM - Optional Worldspace Edits
<details>
  <summary>LDM - Optional Worldspace Edits - Nine-Holes at Arrille's v1.0</summary>
  
  ## LDM - Optional Worldspace Edits - Nine-Holes at Arrille's v1.0

**Requirements**:  
* [**OAAB_Data**](https://www.nexusmods.com/morrowind/mods/49042) by OAAB Team  
* [**Tamriel_Data**](https://www.nexusmods.com/morrowind/mods/44537) by Tamriel Rebuilt and Project Tamriel   

Dialogue in Seyda Neen talks about how the guards are a pack of lazy fetchers who would rather play Nine-holes at Arrille's than do their jobs. But there's no sign of gambling at Arrille's in vanilla. This tiny interior overhaul fixes that by adding a Nine-holes board and various other gambling clutter, as well as a small amount of other misc clutter.  
* Changes cell: Seyda Neen, Arrille's Tradehouse  
* Added nine-holes board and various other gambling paraphernalia to Arrille's  
* A little bit of additional misc OAAB/TD clutter  