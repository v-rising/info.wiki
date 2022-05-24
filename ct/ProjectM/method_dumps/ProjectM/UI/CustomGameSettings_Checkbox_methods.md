Type: CustomGameSettings_Checkbox


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Checkbox
	System.Void Initialize(StunLocalization.LocalizationKey textKey, System.Nullable`1<StunLocalization.LocalizationKey> tooltipKey, System.Boolean defValue, System.Boolean initValue, System.Action`1<System.Boolean> onValueChange)
		ulong local6 = 0
		ProjectM.UI.CustomGameSettings_Checkbox/<>c__DisplayClass6_0 enumeratorInstance = new ProjectM.UI.CustomGameSettings_Checkbox/<>c__DisplayClass6_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.defValue = defValue

		System.Boolean isEmpty = textKey.IsEmpty

		if (isEmpty == False)
		    LocalizedText headerText = this.HeaderText

		    headerText.Set()
		endif
        
		UnityEngine.UI.Toggle toggle = this.Toggle
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged = toggle.onValueChanged

		onValueChanged.RemoveAllListeners()
		UnityEngine.UI.Toggle toggle2 = this.Toggle
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged2 = toggle2.onValueChanged
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'Toggle_OnValueChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		onValueChanged2.AddListener(unityAction) //(UnityAction`1 call)
		UnityEngine.UI.Toggle toggle3 = this.Toggle

		toggle3.set_isOn()

		if ( == 0)
            goto INSN_182AE046C
        endif

		T value = .Value

		System.Boolean isEmpty2 = .IsEmpty

		if (isEmpty2 != False)
            goto INSN_182AE046C
        endif
		ProjectM.UI.SimpleStunButton infoButton = this.InfoButton

		T value2 = .Value
		infoButton.m_NormalTooltipText = constant38

		INSN_182AE046C:
		ProjectM.UI.SimpleStunButton infoButton2 = this.InfoButton

		UnityEngine.Transform transform = infoButton2.transform

		if ( != 0)
            goto INSN_182AE048D
        endif

		INSN_182AE048D:

		T value3 = .Value

		System.Boolean isEmpty3 = .IsEmpty
		System.Boolean local37 = isEmpty3 == False

		[instruction error - managed method being called is null]
		ProjectM.UI.SimpleStunButton resetButton = this.ResetButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = resetButton.m_OnClick

		m_OnClick.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton resetButton2 = this.ResetButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = resetButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(enumeratorInstance, {'<Initialize>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		this._OnValueChange = 0
		UnityEngine.UI.Image modified = this.Modified
		System.Boolean defValue = enumeratorInstance.defValue

		UnityEngine.GameObject gameObject = modified.gameObject
		ulong local52 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local52) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton resetButton3 = this.ResetButton
		System.Boolean local54 = defValue != constant28

		resetButton3.interactable = local54
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Checkbox
	System.Void Initialize(System.String text, System.Nullable`1<StunLocalization.LocalizationKey> tooltipKey, System.Boolean defValue, System.Boolean initValue, System.Action`1<System.Boolean> onValueChange)
		ulong local6 = 0
		ProjectM.UI.CustomGameSettings_Checkbox/<>c__DisplayClass7_0 enumeratorInstance = new ProjectM.UI.CustomGameSettings_Checkbox/<>c__DisplayClass7_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.defValue = defValue
		LocalizedText headerText = this.HeaderText

		headerText.ForceSet(text) //(String text)
		UnityEngine.UI.Toggle toggle = this.Toggle
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged = toggle.onValueChanged

		onValueChanged.RemoveAllListeners()
		UnityEngine.UI.Toggle toggle2 = this.Toggle
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged2 = toggle2.onValueChanged
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'Toggle_OnValueChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		onValueChanged2.AddListener(unityAction) //(UnityAction`1 call)
		UnityEngine.UI.Toggle toggle3 = this.Toggle

		toggle3.set_isOn()

		if ( != 0)

		    T value = .Value

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
		        ProjectM.UI.SimpleStunButton infoButton = this.InfoButton

		        T value2 = .Value
		        infoButton.m_NormalTooltipText = constant35
		    endif
            
		    ProjectM.UI.SimpleStunButton infoButton2 = this.InfoButton

		    UnityEngine.Transform transform = infoButton2.transform

		    if ( != 0)
                goto INSN_182AE07C4
            endif

		    INSN_182AE07C4:

		    T value3 = .Value

		    System.Boolean isEmpty2 = .IsEmpty
		    System.Boolean local34 = isEmpty2 == False

		    [instruction error - managed method being called is null]
		    ProjectM.UI.SimpleStunButton resetButton = this.ResetButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = resetButton.m_OnClick

		    m_OnClick.RemoveAllListeners()
		    ProjectM.UI.SimpleStunButton resetButton2 = this.ResetButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = resetButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(enumeratorInstance, {'<Initialize>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		    this._OnValueChange = 0
		    UnityEngine.UI.Image modified = this.Modified
		    System.Boolean defValue = enumeratorInstance.defValue

		    UnityEngine.GameObject gameObject = modified.gameObject
		    ulong local49 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local49) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.SimpleStunButton resetButton3 = this.ResetButton
		    System.Boolean local51 = defValue != constant25

		    resetButton3.interactable = local51
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Checkbox
	System.Void SetModified(System.Boolean modified, System.Boolean initDiff)
		UnityEngine.UI.Image modified = this.Modified

		UnityEngine.GameObject gameObject = modified.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, initDiff) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton resetButton = this.ResetButton
		initDiff = modified

		resetButton.interactable = initDiff
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Checkbox
	System.Void Toggle_OnValueChange(System.Boolean newValue)
		System.Action`1<System.Boolean> _OnValueChange = this._OnValueChange

		if (_OnValueChange != 0)

		    _OnValueChange.Invoke(newValue) //(T obj)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Checkbox
	System.Void .ctor()

		base..ctor()
		return


