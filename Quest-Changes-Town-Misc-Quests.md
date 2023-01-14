# Misc Quests - Towns
## Balmora
**[Town_Balmora: Larrius Varro Tells A Little Story]**  
**Compatibility**: Contains changes from [**Balmora Rumor Fix**](https://www.nexusmods.com/morrowind/mods/47455) and [**FMI - HulStop**](https://www.nexusmods.com/morrowind/mods/47121).  
* You will no longer be told that Larrius Varro is looking for you until you have a reputation score of at least 6. How would he know that you're good at solving problems like this when you've just stepped off the boat?  
* You can now turn Larrius Varro down by saying you don't want to get involved in this. If you change your mind, you can still complete the quest by killing the bad people as usual.  
* Larrius's "little present" dialogue will now change depending on whether you're a member of the Blades or not. If you haven't joined the Blades, he won't mention that it's from the Emperor. Should make this quest a little more RP-friendly for people using alternative start mods.  
* If the player carries out a bloodbath for Larrius Varro, the two patrons on the roof of the Council Club will relocate to the Eight Plates (move script luce_ldm_bloodbathAftermath) triggered by Larrius Varro dialogue in "work" topic. 
* added getDeadCount checks for the two thugs and Hul in bloodbathAftermath script so they don't get moved/changed if they're dead.
* Added unique greetings for the two patrons before/after the move to the Eight Plates.
* Added new reactions to the massacre:  
&nbsp;&nbsp;&nbsp;&nbsp;  Any Camonna Tong left in Balmora will comment that it's an outrage.  
&nbsp;&nbsp;&nbsp;&nbsp;  Dulnea Ralaal, the proprietor of the Eight Plates, will comment that it's been good for business for her  
&nbsp;&nbsp;&nbsp;&nbsp;  Argonians and Khajiit will comment that they feel safer now.  
&nbsp;&nbsp;&nbsp;&nbsp;  If Banor Seran is still alive, he'll talk about how his business is ruined.  
* Hul's wander radius is set to 1000 (half its vanilla value) by default to prevent her from wandering too close to the Council Club.
* Hul's wander radius will be increased back to (slightly more than) its vanilla value after Larrius Varro Tells A Little Story has been completed and the Camonna Tong thugs are either dead or moved to the Eight Plates.
* Added journal town_balmora < 25 filter to "council club" topic, to reduce topic clutter.
* Also makes the Larrius Varro rumors slightly less annoying:  
&nbsp;&nbsp;&nbsp;&nbsp;  Town_Balmora 1: Checked finished so that it doesn't open the quest in the quest list when you get this rumor.  
&nbsp;&nbsp;&nbsp;&nbsp;  Town_Balmora 5: Checked finished so that it doesn't open the quest in the quest list when you get this rumor.  
&nbsp;&nbsp;&nbsp;&nbsp;  Town_Balmora 10: Checked restart so that it opens the quest if you got one of the other rumors before getting this entry.  
&nbsp;&nbsp;&nbsp;&nbsp;  Town_Balmora 15: Checked restart so that it opens the quest if you got one of the other rumors before getting this entry.  
You can still do the quest, marking it as "Finished" only makes it so that it doesn't clutter your quest list.

## Gnisis
[**Hentus' Pants**]  
**Compatibility**: Integrates changes from [**Alice's Hentus Needs Pants Overhaul**]()/[**Alice's Mega Merge**](https://www.nexusmods.com/morrowind/mods/47466) and Remiros's unreleased Quest Choices mod.  

New choices when dealing with Hainab:
* Original choice intact: raise his disposition to 80
* As a member of the Legion in uniform, order Hentus to give the pants back
* Intimidate Hainab into returning the pants [50 strength]
* Convince Hainab the prank is in poor taste [45 speechcraft]  
New reaction lines depending on how you complete the quest (keep pants, give replacement pair, etc)

New choices when dealing with Hentus:
* Gift him a pair of identical pants. He'll accept them if you insist, but you'll only get one hackle-lo as a reward instead of 3.
* Tell him the reward is inadequate and ask for more [60 speechcraft]
* Hentus' disposition will now drop if you decide to keep the pants. Keeping them will also finish the quest. Added a new reaction line if you do decide to keep them.

* Choices are now written dialogue rather than actions
* Added a new response at journal ms_hentuspants = 10 "Please hurry, this river is cold." rather than repeating the request to find the pants.

## Pelagiad
**[Ahnassi: Smooth Moves]**  
* Removes the gender restrictions on Ahnassi's romance.
* Restores the 50 agility requirement  
* Adds a line to account for her bisexuality; female players are no longer addressed as male  
* Ahnassi will now put on the flamemirror robe if you give it to her  

**[Beauty and the Bandit]**  
Compatibility: Merges and extends changes from [**GAMA**](https://www.nexusmods.com/morrowind/mods/46797).  
* Adds new dialogue option: you can now try to talk Maurrie out of it by telling her its a terrible idea. She'll refuse to see sense, but you can try. Provides a RP option for a "tactful, responsible adult" response, rather than "for the sake of love!" or "you're a blithering moron, I'm not helping". 
* If you kissed Nels Llendo, you now have the option to tell Maurrie you know what she means.
* Maurrie and Nelos's story will continue: they'll be relocated after you deliver the note. Keep an eye out for them on your travels, and find out what happens to them - your reaction to the story will determine the final outcome.  
* Spoiler: Maurrie will reappear in Sadrith Mora at Dirty Muriel's. Nelos will reappear in jail in Ebonheart.  
* Spoiler: Adds some dialogue to the patrons of Dirty Muriel's depending on the choices you make.  

[ **Nels Llendo** ]  
**Compatibility**: Includes changes from [**Sexual Harassment Remover**](https://www.nexusmods.com/morrowind/mods/48541) module 11 - Nels Llendo - Expander, and 
* SHR: You now have the option to tell Nels he's being a boor by asking for kisses at swordpoint.  
* Ladies have the option of trying to steal his purse while kissing him.  
* If you're high enough level, you can intimidate him into not attacking/kissing you.  
* You can now ask Nels for another kiss when he moves to the Halfway Tavern, if you kissed him the first time round, and if your disposition is high enough. Otherwise he'll tell you he'd sooner kiss a guar ;)
* He won't kiss you if you're diseased, though.
* Locals now have more commentary about him (a lot of which was vanilla, just difficult to trigger).  
* He also has a whole host of new flavour greetings, and will comment on the note from Nelos if you have it in your inventory.

## Seyda Neen
**[MS_LookOut: Fargoth's Hiding Place]**  
* Adds new quest option:  
&nbsp;&nbsp;&nbsp;&nbsp; - You can now tell Fargoth that Hrisskar is looking for his hiding place. Will set off an alternate chain of events based around the rumors of Hrisskar's financial troubles. Inspired by Alice's [**Fargoth in Distress**](https://www.nexusmods.com/morrowind/mods/45752) mod, but a different implementation.  
* New dialogue from some NPCs about *[Fargoth's Hiding Place]* - eg Arrille will have a disposition drop if you ask him about it before warning Fargoth about Hrisskar, or after you rob Fargoth. They're friends, after all.  
* New dialogue for Fargoth about *[someone in particular]* depending on the status of this quest.  
* New *[latest rumors]* line for Arrille depending on the quest status.  
* Spoiler: Hrisskar will be sent to Hla Oad with the Coast Guard after you warn Fargoth about his plans. Unfortunately for Hrisskar, he owes some people around there some money, and since he didn't get it from Fargoth...
* Spoiler: It's the Camonna Tong, and they ain't pleased. Adds some dialogue to CT and other locals in Hla Oad about Hrisskar - before and after you find the body. 
* Now includes Khajiit-specific dialogue.  
* Spoiler: Hrisskar's body will appear in the swamps south of Hla Oad. Take the good news back to Fargoth and have a drink with your buddy to celebrate.    

**[MV_DeadTaxMan: Death of a Taxman/Murder of Processus Vitellius]**
* Adds new quest options:  
&nbsp;&nbsp;&nbsp;&nbsp; - It's now possible to start the quest by asking Thavere Vedrano about "someone in particular".  
&nbsp;&nbsp;&nbsp;&nbsp; - After speaking to Thavere Vedrano, you can now take your suspicions to Socucius Ergalla and get his permission to dispense justice. He'll assign a guard to listen outside the door when you confront Foryn Gilnith and help you execute him if you get a confession. This makes it possible for pacifist characters to complete the quest without killing.  
* Slight tweaks to Thavere Vedrano's dialogue.  
* New dialogue entries for *[murder of Processus Vitellius]*, for eg. Fargoth and people in the Census and Excise Offices.  
* Permacorpse disposal: Socucius Ergalla will now arrange for Processus Vitellius's burial when you tell him about the murder.  
* Some tweaks to vanilla dialogue.  

## Tel Branora
[ **Therana vs Trerayna** ]  
* If Trerayna Dalen is dead, people in Tel Branora will no longer tell you about her camp if you ask about "someone in particular".

## Vivec
[**The Bad Actor**]  
**Compatibility**: Includes changes from [**GAMA**](https://www.nexusmods.com/morrowind/mods/46797)  
* Marcel Maurard will relocate to be closer to his new patron after the quest. 
* Miun-Gei's quest greeting filtering changed so that it will appear even if the player has already heard the rumor about the quest. Before, hearing the rumor blocked the quest.
* Marcel Maurard will give his greeting even before you've heard about the quest, because he's an annoying fool, he should be annoying people.
* Marcel Maurard's wander radius set to 0, and he's moved to stand outside Miun-Gei's shop.