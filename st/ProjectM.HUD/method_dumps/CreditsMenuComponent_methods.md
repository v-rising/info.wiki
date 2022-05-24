Type: CreditsMenuComponent


	Generated Pseudocode:

	Declaring Type: CreditsMenuComponent
	System.Void Start()
		ulong local1 = 0

		this.AddLogo()
		UnityEngine.TextAsset stunlockList = this.StunlockList

		System.String text = stunlockList.text
		System.Int32 1 = 1
		System.Char[] local8 = new System.Char[0]
		System.Int64 local9 = 10
		local8[0] = local9

		System.String[] stringArray = text.Split(local8) //(Char[] separator)

		this.AddCategory("Developed by", 42) //(String personName, Single fontSize)

		this.AddLogo()
		System.Int32 length = stringArray.Length

		if (local1 < length)
		    System.String string = stringArray[local1]

		    this.AddStandardName(string, 36) //(String personName, Single fontSize)
		    local1 += 1
		endif
        
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry = new CreditsMenuComponent/SpacingEntry()

		spacingEntry..ctor()
		spacingEntry.Height = 100

		_UpcomingEntries.Add(spacingEntry) //(T item)
		UnityEngine.TextAsset stunlockAdditionalList = this.StunlockAdditionalList

		System.String text2 = stunlockAdditionalList.text
		System.Int64 local25 = 1
		System.Char[] local26 = new System.Char[1]
		local26[0] = local9

		System.String[] stringArray2 = text2.Split(local26) //(Char[] separator)

		this.AddSubCategory("Additional Development", 24) //(String personName, Single fontSize)
		System.Int32 length2 = stringArray2.Length

		if (local1 >= length2)
            goto INSN_18141E303
        endif
		System.String string2 = stringArray2[local1]

		this.AddStandardName(string2, 36) //(String personName, Single fontSize)
		local1 += 1

		INSN_18141E303:
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries2 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry2 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry2..ctor()
		spacingEntry2.Height = 100

		_UpcomingEntries2.Add(spacingEntry2) //(T item)

		this.AddCategory("External", 42) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries3 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry3 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry3..ctor()
		spacingEntry3.Height = 50

		_UpcomingEntries3.Add(spacingEntry3) //(T item)

		this.AddSubCategory("Music", 24) //(String personName, Single fontSize)

		this.AddStandardName("Aleksandria Migova", 36) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries4 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry4 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry4..ctor()
		spacingEntry4.Height = 150

		_UpcomingEntries4.Add(spacingEntry4) //(T item)

		this.AddSubCategory("Trailer Work", 24) //(String personName, Single fontSize)

		this.AddStandardName("Florian Harguindeguy", 36) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries5 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry5 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry5..ctor()
		spacingEntry5.Height = 150

		_UpcomingEntries5.Add(spacingEntry5) //(T item)

		this.AddCategory("Additional Sound Design by Sonigon", 42) //(String personName, Single fontSize)

		this.AddStandardName("Victor Engström", 36) //(String personName, Single fontSize)

		this.AddStandardName("Vile Hartman", 36) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries6 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry6 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry6..ctor()
		spacingEntry6.Height = 150

		_UpcomingEntries6.Add(spacingEntry6) //(T item)

		this.AddCategory("Additional Website Development", 42) //(String personName, Single fontSize)

		this.AddStandardName("Alexander Hermansson", 36) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries7 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry7 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry7..ctor()
		spacingEntry7.Height = 150

		_UpcomingEntries7.Add(spacingEntry7) //(T item)

		this.AddCategory("Voice Acting by South Cadence Studios", 42) //(String personName, Single fontSize)

		this.AddSubCategory("Director", 24) //(String personName, Single fontSize)

		this.AddStandardName("Amber Lee Connors", 36) //(String personName, Single fontSize)

		this.AddSubCategory("Audio Engineers", 24) //(String personName, Single fontSize)

		this.AddStandardName("Sawyer Pfledderer", 36) //(String personName, Single fontSize)

		this.AddStandardName("Natalie Van Sistine", 36) //(String personName, Single fontSize)

		this.AddSubCategory("Talent Coordinator", 24) //(String personName, Single fontSize)

		this.AddStandardName("Sarah Poulsen", 36) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries8 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry8 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry8..ctor()
		spacingEntry8.Height = 100

		_UpcomingEntries8.Add(spacingEntry8) //(T item)
		System.Collections.Generic.List`1<VOCredits> voiceActors = this.VoiceActors

		voiceActors.Sort()

		this.AddCategory("Voice Actors", 42) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<VOCredits> voiceActors2 = this.VoiceActors
		System.Int64 local75 = 44

		while (local1 < )
		    ulong local76 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = voiceActors2._items
		    T t = _items[local1]

		    System.String string3 = StunLocalization.Localization.Get()

		    this.AddSubCategory(string3, 24) //(String personName, Single fontSize)
		    System.Collections.Generic.List`1<VOCredits> voiceActors3 = this.VoiceActors
		    ulong local84 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int64 local86 = 1
		    System.Char[] local87 = new System.Char[1]
		    local87[0] = local75

		    System.String[] stringArray3 = .Split(local87) //(Char[] separator)

		    if (local1 < stringArray3.Length)
		        System.String string4 = stringArray3[local1]

		        this.AddStandardName(string4, 36) //(String personName, Single fontSize)
		        local1 += 1
		    endwhile
            
		    goto INSN_18141EFFE
            
		    System.Collections.Generic.List`1<VOCredits> voiceActors4 = this.VoiceActors
		    local1 += 1
		    local1 += 24
		endwhile
        
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries9 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry9 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry9..ctor()
		spacingEntry9.Height = 150

		_UpcomingEntries9.Add(spacingEntry9) //(T item)

		this.AddCategory("Translations by Localize Direct", 42) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries10 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry10 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry10..ctor()
		spacingEntry10.Height = 150

		_UpcomingEntries10.Add(spacingEntry10) //(T item)

		this.AddCategory("Cinematic Trailer by REZ CREATIVE", 42) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries11 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry11 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry11..ctor()
		spacingEntry11.Height = 150

		_UpcomingEntries11.Add(spacingEntry11) //(T item)

		this.AddCategory("Additional International Communications by Plan of Attack", 36) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries12 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry12 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry12..ctor()
		spacingEntry12.Height = 150

		_UpcomingEntries12.Add(spacingEntry12) //(T item)

		this.AddCategory("QA Performed by", 42) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries13 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry13 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry13..ctor()
		spacingEntry13.Height = 50

		_UpcomingEntries13.Add(spacingEntry13) //(T item)

		this.AddLogo()

		this.AddStandardName("Alexis Delarosbil", 36) //(String personName, Single fontSize)

		this.AddStandardName("Carolljo Maher", 36) //(String personName, Single fontSize)

		this.AddStandardName("Dalaël Fournelle", 36) //(String personName, Single fontSize)

		this.AddStandardName("Isabelle Savard-Filteau", 36) //(String personName, Single fontSize)

		this.AddStandardName("Jast Aubin", 36) //(String personName, Single fontSize)

		this.AddStandardName("Jonathan Larivière-Lefebvre", 36) //(String personName, Single fontSize)

		this.AddStandardName("Julianne Legault", 36) //(String personName, Single fontSize)

		this.AddStandardName("Kevin Néron", 36) //(String personName, Single fontSize)

		this.AddStandardName("Kevin Prouxl", 36) //(String personName, Single fontSize)

		this.AddStandardName("Laura Cousillas", 36) //(String personName, Single fontSize)

		this.AddStandardName("Louis St-Denis", 36) //(String personName, Single fontSize)

		this.AddStandardName("Maryse Melançon", 36) //(String personName, Single fontSize)

		this.AddStandardName("Michael Cousillas", 36) //(String personName, Single fontSize)

		this.AddStandardName("Normand Chartier-Prévost", 36) //(String personName, Single fontSize)

		this.AddStandardName("Olivier Gauthier-Landry", 36) //(String personName, Single fontSize)

		this.AddStandardName("Olivier Hallé-Malette", 36) //(String personName, Single fontSize)

		this.AddStandardName("Patrick Joly", 36) //(String personName, Single fontSize)

		this.AddStandardName("Sandra Malenfant", 36) //(String personName, Single fontSize)

		this.AddStandardName("Sandrine Mecteau", 36) //(String personName, Single fontSize)

		this.AddStandardName("Sébastien Pruneau", 36) //(String personName, Single fontSize)

		this.AddStandardName("Thibault Armando", 36) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries14 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry14 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry14..ctor()
		spacingEntry14.Height = 300

		_UpcomingEntries14.Add(spacingEntry14) //(T item)

		this.AddCategory("Developed Using", 42) //(String personName, Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries15 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry15 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry15..ctor()
		spacingEntry15.Height = 150

		_UpcomingEntries15.Add(spacingEntry15) //(T item)

		this.AddLogo()

		this.AddLogo()

		this.AddLogo()
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries16 = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry16 = new CreditsMenuComponent/SpacingEntry()

		spacingEntry16..ctor()
		spacingEntry16.Height = 200

		_UpcomingEntries16.Add(spacingEntry16) //(T item)
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: CreditsMenuComponent
	System.Void AddLogo(UnityEngine.Sprite Image, System.Single preSpacing, System.Single postSpacing, System.Single scale)

		if (constant1 == 0)
		endif
        
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries = this._UpcomingEntries
		CreditsMenuComponent/ImageCreditsEntry imageCreditsEntry = new CreditsMenuComponent/ImageCreditsEntry()

		imageCreditsEntry..ctor()
		imageCreditsEntry.Image = Image
		imageCreditsEntry.PreSpacing = preSpacing
		imageCreditsEntry.Scale = 0
		imageCreditsEntry.PostSpacing = postSpacing

		_UpcomingEntries.Add(imageCreditsEntry) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CreditsMenuComponent
	System.Void Update()
		UnityEngine.RectTransform entriesParent = this.EntriesParent
		ulong local2 = 0

		UnityEngine.Rect rect = .rect
		ulong local6 = 0
		ulong local7 = 0
		System.Collections.Generic.List`1<UnityEngine.RectTransform> entries = this.Entries
		System.Int32 32 = 32
		ulong local10 = 0

		while (local7 < )
		    ulong local11 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = entries._items
		     local13 = _items[]

		    if (local6 != 0)
		        System.Collections.Generic.List`1<UnityEngine.RectTransform> entries2 = this.Entries
		        System.Int32 -1 = 4294967295

		        UnityEngine.Vector3 localPosition = entries2.localPosition
		        System.Single single = localPosition.z

		        UnityEngine.Rect rect2 = single.rect

		        [instruction error - managed method being called is null]
		    else

		        UnityEngine.Vector3 localPosition2 = local11.localPosition
		        ulong local24 = 0

		        System.Single deltaTime = UnityEngine.Time.deltaTime
		        System.Single local27 = deltaTime * this.Speed
		    endif
            

		    local13.set_localPosition()

		    UnityEngine.Vector3 localPosition3 = local13.localPosition

		    UnityEngine.Rect rect3 = local13.rect

		    UnityEngine.Vector2 size = .size

		    [instruction error - managed method being called is null]

		    UnityEngine.Vector3 localPosition4 = .localPosition

		    [instruction error - managed method being called is null]
		    ulong local40 = 0

		    if (local40 != 0)
                goto INSN_18141F35B
            endif
		    ulong local41 = 0

		    INSN_18141F35B:
		    ulong local42 = 0

		    if (local42 == 0)
                goto INSN_18141F3BE
            endif

		    UnityEngine.GameObject gameObject = local13.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		    System.Collections.Generic.List`1<UnityEngine.RectTransform> entries3 = this.Entries

		    entries3.RemoveAt(local6) //(Int32 index)

		    INSN_18141F3BE:
		    System.Collections.Generic.List`1<UnityEngine.RectTransform> entries4 = this.Entries
		    local6 += 1
		     += 8
		    local7 = local6
		endwhile
        

		if (local41 == 0)
            goto INSN_18141F404
        endif
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries = this._UpcomingEntries

		if ( <= 0)
            goto INSN_18141F404
        endif

		this.InstantiateNextEntry()
		System.Collections.Generic.List`1<UnityEngine.RectTransform> entries5 = this.Entries

		INSN_18141F404:

		if ( != 0)
            goto INSN_18141F429
        endif
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries2 = this._UpcomingEntries

		if ( == 0)
            goto INSN_18141F437
        endif

		INSN_18141F429:
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		if (_UpcomingEntries2 == 0)
            goto INSN_18141F441
        endif

		INSN_18141F437:
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)

		INSN_18141F441:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CreditsMenuComponent
	System.Void AddStandardName(System.String personName, System.Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries = this._UpcomingEntries
		CreditsMenuComponent/TextCreditsEntry textCreditsEntry = new CreditsMenuComponent/TextCreditsEntry()

		textCreditsEntry..ctor()
		textCreditsEntry.Text = personName
		textCreditsEntry.PreSpacing = 15
		textCreditsEntry.FontSize = fontSize
		textCreditsEntry.PostSpacing = 15

		_UpcomingEntries.Add(textCreditsEntry) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CreditsMenuComponent
	System.Void AddCategory(System.String personName, System.Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries = this._UpcomingEntries
		CreditsMenuComponent/TextCreditsEntry textCreditsEntry = new CreditsMenuComponent/TextCreditsEntry()

		textCreditsEntry..ctor()
		textCreditsEntry.Text = personName
		textCreditsEntry.PreSpacing = 15
		textCreditsEntry.FontSize = fontSize
		textCreditsEntry.PostSpacing = 15

		_UpcomingEntries.Add(textCreditsEntry) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CreditsMenuComponent
	System.Void AddSubCategory(System.String personName, System.Single fontSize)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries = this._UpcomingEntries
		CreditsMenuComponent/TextCreditsEntry textCreditsEntry = new CreditsMenuComponent/TextCreditsEntry()

		textCreditsEntry..ctor()
		textCreditsEntry.Text = personName
		textCreditsEntry.PreSpacing = 50
		textCreditsEntry.FontSize = fontSize

		_UpcomingEntries.Add(textCreditsEntry) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CreditsMenuComponent
	System.Void AddSpacing(System.Single spacing)
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries = this._UpcomingEntries
		CreditsMenuComponent/SpacingEntry spacingEntry = new CreditsMenuComponent/SpacingEntry()

		spacingEntry..ctor()
		spacingEntry.Height = spacing

		_UpcomingEntries.Add(spacingEntry) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CreditsMenuComponent
	System.Void InstantiateNextEntry()
		UnityEngine.RectTransform entriesParent = this.EntriesParent

		UnityEngine.Rect rect = .rect
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> _UpcomingEntries = this._UpcomingEntries

		if ( <= 0)
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = _UpcomingEntries._items
		T local9 = _items[0]
		ulong local10 = 0

		_UpcomingEntries.RemoveAt(local10) //(Int32 index)

		if (local9 == 0)
            goto INSN_18141DC6C
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ("{il2cpp array field local8->}" != TextCreditsEntry)
            goto INSN_18141DAFF
        endif

		INSN_18141DAFF:
		ulong local11 = 0

		if (local9 != 0)
            goto INSN_18141DD6D
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != ImageCreditsEntry)
            goto INSN_18141DB3D
        endif

		INSN_18141DB3D:
		ulong local13 = 0

		if (local9 != 0)
            goto INSN_18141DC9E
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != SpacingEntry)
            goto INSN_18141DB7A
        endif

		INSN_18141DB7A:
		ulong local14 = 0

		if (local9 == 0)
            goto INSN_18141DC6C
        endif
		UnityEngine.RectTransform entriesParent2 = this.EntriesParent
		CreditsSpacingEntry spacingPrefab = this.SpacingPrefab

		CreditsSpacingEntry creditsSpacingEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<CreditsSpacingEntry>(spacingPrefab, entriesParent2) //(T prefab, RectTransform anchor)
		  = .
		UnityEngine.RectTransform rect2 = creditsSpacingEntry.Rect

		rect2.set_sizeDelta()

		UnityEngine.Transform transform = creditsSpacingEntry.transform
		ulong local22 = 0

		[instruction error - managed method being called is null]
		System.Single local23 =  * 0.5

		transform.localPosition = local22
		System.Collections.Generic.List`1<UnityEngine.RectTransform> entries = this.Entries

		UnityEngine.Transform transform2 = creditsSpacingEntry.transform

		if (transform2 == 0)
            goto INSN_18141DC5A
        endif

		INSN_18141DC5A:

		entries.Add()

		INSN_18141DC6C:
		return

		INSN_18141DC9E:
		  = entries.

		CreditsImageEntry creditsImageEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<CreditsImageEntry>()
		UnityEngine.UI.Image image = creditsImageEntry.Image

		image.set_sprite()
		UnityEngine.UI.Image image2 = creditsImageEntry.Image

		StunShared.UI.UIHelper.SetNativeSize(image2) //(Image image)
		UnityEngine.UI.Image image3 = creditsImageEntry.Image
		ulong local35 = 0

		UnityEngine.Transform transform3 = image3.transform

		transform3.localScale = local35
		UnityEngine.RectTransform preSpacingRect = creditsImageEntry.PreSpacingRect

		preSpacingRect.sizeDelta = local35
		UnityEngine.RectTransform postSpacingRect = creditsImageEntry.PostSpacingRect

		INSN_18141DD6D:
		  = entries.

		CreditsTextEntry creditsTextEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<CreditsTextEntry>()
		TMPro.TextMeshProUGUI text = creditsTextEntry.Text

		text.set_text()
		TMPro.TextMeshProUGUI text2 = creditsTextEntry.Text

		text2.set_fontSize()
		UnityEngine.RectTransform preSpacingRect2 = creditsTextEntry.PreSpacingRect

		preSpacingRect2.set_sizeDelta()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CreditsMenuComponent
	System.Void .ctor()
		System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry> list = new System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry>()

		list..ctor()
		this._UpcomingEntries = list

		base..ctor()
		return


