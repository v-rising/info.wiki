Type: TutorialUtilities


	Generated Pseudocode:

	Declaring Type: TutorialUtilities
	static System.Void UpdateGenericTutorialUI(ProjectM.UI.TutorialObjective tutorialObjective, ProjectM.InputFlag input)
		ulong local3 = 0
		ulong local4 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		inputSystem.GetKeyInputMap()

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean == False)
		else

		    System.String name = input.name

		    System.Boolean boolean2 = name.Contains("LMB") //(String value)

		    if (boolean2 == False)

		        System.String name2 = name.name

		        System.Boolean boolean3 = name2.Contains("RMB") //(String value)

		        if (boolean3 == False)

		            System.String name3 = name2.name

		            System.Boolean boolean4 = name3.Contains("MMB") //(String value)
		        else
		        endif
                
		        UnityEngine.GameObject button = tutorialObjective.Button

		        StunShared.UI.UIHelper.SetActive(button, True) //(GameObject gameObject, Boolean isActive)
		        UnityEngine.UI.Image keybindImage = tutorialObjective.KeybindImage

		        UnityEngine.GameObject gameObject = keybindImage.gameObject

		        StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		        System.Collections.Generic.List`1<LocalizedText> text = tutorialObjective.Text

		        if ( > local3)
                    goto INSN_180FCD196
                endif
		        ulong local30 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_180FCD196:
		        T[] _items = text._items
		        System.Collections.Generic.List`1<StunLocalization.LocalizationKey> keyMapping = tutorialObjective.KeyMapping
		        T local33 = _items[0]

		        if ( > 0)
                    goto INSN_180FCD1B8
                endif
		        ulong local34 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_180FCD1B8:
		        T[] _items2 = keyMapping._items
		        T local36 = _items2[0]

		        local33.Set()
		        System.Collections.Generic.List`1<StunLocalization.LocalizationKey> keyMapping2 = tutorialObjective.KeyMapping

		        if ( > 1)
                    goto INSN_180FCD1F6
                endif
		        ulong local39 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_180FCD1F6:
		        T[] _items3 = keyMapping2._items
		        T local42 = _items3[2]

		        System.Boolean isEmpty = local39.IsEmpty
		        System.Collections.Generic.List`1<LocalizedText> text2 = tutorialObjective.Text

		        if (isEmpty != False)
                    goto INSN_180FCD2A7
                endif

		        if ( > 1)
                    goto INSN_180FCD22F
                endif
		        ulong local45 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_180FCD22F:
		        T[] _items4 = text2._items
		        T local47 = _items4[1]

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()
		        System.Collections.Generic.List`1<LocalizedText> text3 = tutorialObjective.Text

		        if ( > 1)
                    goto INSN_180FCD25F
                endif
		        ulong local49 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_180FCD25F:
		        T[] _items5 = text3._items
		        System.Collections.Generic.List`1<StunLocalization.LocalizationKey> keyMapping3 = tutorialObjective.KeyMapping
		        T local52 = _items5[1]

		        if ( > 1)
                    goto INSN_180FCD281
                endif
		        ulong local53 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_180FCD281:
		        T[] _items6 = keyMapping3._items
		        T local55 = _items6[2]

		        local52.Set()

		        INSN_180FCD2A7:

		        if ( > 1)
                    goto INSN_180FCD2BD
                endif
		        ulong local57 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_180FCD2BD:
		        T[] _items7 = keyMapping3._items
		        T local60 = _items7[1]

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()
		        System.Collections.Generic.List`1<LocalizedText> text4 = tutorialObjective.Text

		        if ( > 2)
                    goto INSN_180FCD2ED
                endif
		        ulong local62 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_180FCD2ED:
		        T[] _items8 = text4._items
		        T local65 = _items8[2]

		        StunShared.UI.UIHelper.SetActive<LocalizedText>(local62, "value") //(T behaviour, Boolean isActive)
		        T local67 = _items8[0]
		        T local68 = _items8[2]

		        local65.SetKeyValue()
		        UnityEngine.UI.Image keybindImage2 = tutorialObjective.KeybindImage

		        keybindImage2.set_sprite()

		        UnityEngine.RectTransform rect = tutorialObjective.Rect

		        UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(rect) //(RectTransform layoutRoot)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialUtilities
	static System.Void CompleteTutorialObjective(StunShared.UI.TutorialObjectiveType tutorialObjective)
		System.Int32 local1 = tutorialObjective.value__
		ulong local2 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		ulong local5 = 0
		System.String localPath = ProjectM.ClientSettings.LocalPath

		clientSettings.SaveToPath(localPath, True, local5) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialUtilities
	static System.Void ClearTutorialObjectives()
		ulong local0 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		gameClient.CompletedTutorials = 0
		ulong local3 = 0
		System.String localPath = ProjectM.ClientSettings.LocalPath

		clientSettings.SaveToPath(localPath, True, local3) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: TutorialUtilities
	static System.Boolean HasCompletedTutorials(StunShared.UI.TutorialObjectiveType tutorialObjective)
		System.Int32 local1 = tutorialObjective.value__
		ulong local2 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		System.Int32 completedTutorials = gameClient.CompletedTutorials
		System.Boolean local6 = completedTutorials == local1
		return local6
		throw new System.NullReferenceException()


