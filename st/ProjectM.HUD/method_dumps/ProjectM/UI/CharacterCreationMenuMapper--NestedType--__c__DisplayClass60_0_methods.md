Type: <>c__DisplayClass60_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper/<>c__DisplayClass60_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper/<>c__DisplayClass60_0
	System.Void <InitializeMenu>b__0(UnityEngine.EventSystems.PointerEventData eventData)
		ulong local2 = 0

		System.Single unscaledDeltaTime = UnityEngine.Time.unscaledDeltaTime
		ProjectM.UI.CharacterCreationMenuMapper <>4__this = this.<>4__this
		ProjectM.UI.CharacterCreationMenu menu = this.menu
		UnityEngine.Vector2 delta = eventData.<delta>k__BackingField
		System.Single local7 = delta * menu.RotationSpeedDragFactor
		<>4__this._RotationSpeed = local7
		UnityEngine.Vector2 delta2 = eventData.<delta>k__BackingField
		System.Single local9 = delta2 * menu.RotationSpeedDragFactor
		<>4__this._RotationX = local9
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper/<>c__DisplayClass60_0
	System.Void <InitializeMenu>b__1(UnityEngine.EventSystems.PointerEventData eventData)
		ProjectM.UI.CharacterCreationMenuMapper <>4__this = this.<>4__this
		<>4__this._IsDragging = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper/<>c__DisplayClass60_0
	System.Void <InitializeMenu>b__2(UnityEngine.EventSystems.PointerEventData eventData)
		ProjectM.UI.CharacterCreationMenuMapper <>4__this = this.<>4__this
		<>4__this._IsDragging = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper/<>c__DisplayClass60_0
	System.Void <InitializeMenu>b__3(System.String newValue)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern(newValue, "[
        	]+", 2) //(String& input, String regexPattern, RegexOptions options)

		if (boolean != False)
		    ProjectM.UI.CharacterCreationMenuMapper <>4__this = this.<>4__this
		    ProjectM.UI.CharacterCreationScreen _CharacterCreationScreen = <>4__this._CharacterCreationScreen
		    TMPro.TMP_InputField nameInputField = _CharacterCreationScreen.NameInputField

		    nameInputField.SetTextWithoutNotify(newValue) //(String input)
		endif
        
		return
		throw new System.NullReferenceException()


