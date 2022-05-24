Type: TutorialObjective_Move


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Move
	StunShared.UI.TutorialObjectiveType get_Type()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Move
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Move
	System.Void UpdateUI()
		ulong local1 = 0
		ulong local2 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		System.Int32 1 = 1

		inputSystem.GetInputFlagFromAnalogInputMap()
		System.Collections.Generic.List`1<LocalizedText> text = this.Text

		if ( <= 3)
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = text._items
		ulong local8 = 0
		T local9 = _items[3]

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		local9.SetKeyValue()
		ulong local15 = 0

		ProjectM.InputSystem inputSystem2 = ProjectM.InputHelper.GetInputSystem()
		ulong local17 = 0
		System.Int32 1 = 1

		inputSystem2.GetInputFlagFromAnalogInputMap(1, local17, local8, local15, local18) //(AnalogInput analogInputType, Boolean positive, String& inputText, Sprite& inputIcon, Boolean primary)
		System.Collections.Generic.List`1<LocalizedText> text2 = this.Text

		if ( > 1)
            goto INSN_180FC86BE
        endif
		ulong local20 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_180FC86BE:
		T[] _items2 = text2._items
		ulong local22 = 0
		T local23 = _items2[1]

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create(local20, "value") //(String key, String value)

		local23.SetKeyValue()
		ulong local29 = 0

		ProjectM.InputSystem inputSystem3 = ProjectM.InputHelper.GetInputSystem()

		inputSystem3.GetInputFlagFromAnalogInputMap(2, True, local22, local29, local31) //(AnalogInput analogInputType, Boolean positive, String& inputText, Sprite& inputIcon, Boolean primary)
		System.Collections.Generic.List`1<LocalizedText> text3 = this.Text

		if ( > local1)
            goto INSN_180FC8764
        endif
		ulong local33 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_180FC8764:
		T[] _items3 = text3._items
		ulong local35 = 0
		T local36 = _items3[0]

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create(local33, "value") //(String key, String value)

		local36.SetKeyValue()
		ulong local42 = 0

		ProjectM.InputSystem inputSystem4 = ProjectM.InputHelper.GetInputSystem()
		ulong local44 = 0
		System.Int32 2 = 2

		inputSystem4.GetInputFlagFromAnalogInputMap(2, local44, local35, local42, local45) //(AnalogInput analogInputType, Boolean positive, String& inputText, Sprite& inputIcon, Boolean primary)
		System.Collections.Generic.List`1<LocalizedText> text4 = this.Text

		if ( > 2)
            goto INSN_180FC880A
        endif
		ulong local47 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_180FC880A:
		T[] _items4 = text4._items
		T local50 = _items4[2]

		StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create(local47, "value") //(String key, String value)

		local50.SetKeyValue()

		UnityEngine.RectTransform rect = base.Rect

		UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(rect) //(RectTransform layoutRoot)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Move
	System.Void LateUpdate()

		if ( != 0)

		    this.UpdateUI()
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Move
	System.Void .ctor()

		base..ctor()
		return


