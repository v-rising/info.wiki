Type: AbilityBarEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarEntry
	System.Boolean get_IsHovered()
		System.Boolean IsHovered = this.<IsHovered>k__BackingField
		return IsHovered



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarEntry
	System.Void set_IsHovered(System.Boolean value)
		this.<IsHovered>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarEntry
	System.Void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarEntry
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		this.<IsHovered>k__BackingField = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarEntry
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		this.<IsHovered>k__BackingField = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarEntry
	System.Void Awake()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.AbilityBarEntry>(this, True) //(T behaviour, Boolean isActive)
		TMPro.TextMeshProUGUI cooldownText = this.CooldownText

		UnityEngine.GameObject gameObject = cooldownText.gameObject
		ulong local5 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image cooldownFillImage = this.CooldownFillImage

		UnityEngine.GameObject gameObject2 = cooldownFillImage.gameObject
		ulong local10 = 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local10) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image manaFillImage = this.ManaFillImage

		UnityEngine.GameObject gameObject3 = manaFillImage.gameObject
		ulong local15 = 0

		StunShared.UI.UIHelper.SetActive(gameObject3, local15) //(GameObject gameObject, Boolean isActive)
		TMPro.TextMeshProUGUI chargesText = this.ChargesText

		UnityEngine.GameObject gameObject4 = chargesText.gameObject
		ulong local20 = 0

		StunShared.UI.UIHelper.SetActive(gameObject4, local20) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image chargesCooldownImage = this.ChargesCooldownImage

		UnityEngine.GameObject gameObject5 = chargesCooldownImage.gameObject
		ulong local25 = 0

		StunShared.UI.UIHelper.SetActive(gameObject5, local25) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image abilityIconImage = this.AbilityIconImage

		UnityEngine.GameObject gameObject6 = abilityIconImage.gameObject
		ulong local30 = 0

		StunShared.UI.UIHelper.SetActive(gameObject6, local30) //(GameObject gameObject, Boolean isActive)
		TMPro.TextMeshProUGUI keybindText = this.KeybindText
		ulong local33 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(keybindText, local33) //(Object x, Object y)

		if (boolean != False)
		    TMPro.TextMeshProUGUI keybindText2 = this.KeybindText

		    UnityEngine.GameObject gameObject7 = keybindText2.gameObject
		    ulong local39 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject7, local39) //(GameObject gameObject, Boolean isActive)
		endif
        
		UnityEngine.UI.Image keybindImage = this.KeybindImage
		ulong local42 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(keybindImage, local42) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18254C605
        endif
		UnityEngine.UI.Image keybindImage2 = this.KeybindImage

		UnityEngine.GameObject gameObject8 = keybindImage2.gameObject
		ulong local48 = 0

		StunShared.UI.UIHelper.SetActive(gameObject8, local48) //(GameObject gameObject, Boolean isActive)

		INSN_18254C605:
		UnityEngine.UI.Image chargeUpFillImage = this.ChargeUpFillImage
		ulong local51 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(chargeUpFillImage, local51) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_18254C65B
        endif
		UnityEngine.UI.Image chargeUpFillImage2 = this.ChargeUpFillImage

		UnityEngine.GameObject gameObject9 = chargeUpFillImage2.gameObject
		ulong local57 = 0

		StunShared.UI.UIHelper.SetActive(gameObject9, local57) //(GameObject gameObject, Boolean isActive)

		INSN_18254C65B:
		TMPro.TextMeshProUGUI cooldownText2 = this.CooldownText

		UnityEngine.Color color = .color
		this._CurrentUIState.CooldownTextColor = constant39
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarEntry
	System.Void SetData(ProjectM.UI.AbilityBarEntry/Data& data, System.Nullable`1<System.Single> currentMana, ProjectM.InputSystem inputSystem)
		System.Int32 80 = 80
		ProjectM.PrefabGUID abilityId = data.AbilityId
		ulong local6 = 0

		[instruction error - managed method being called is null]
		System.Int32 local8 = abilityId.GuidHash

		[instruction error - managed method being called is null]

		if (Object != 0)
		else
		endif
        
		UnityEngine.CanvasGroup alpha = this.Alpha

		System.Single alpha2 = alpha.alpha

		if (alpha == 0)
            goto INSN_18254C7BA
        endif
		UnityEngine.CanvasGroup alpha3 = this.Alpha

		alpha3.alpha = 1

		INSN_18254C7BA:
		ProjectM.PrefabGUID abilityId2 = data.AbilityId
		ulong local15 = 0
		this.AbilityId = abilityId2
		ProjectM.PrefabGUID abilityId3 = data.AbilityId

		[instruction error - managed method being called is null]
		System.Int32 local18 = abilityId2.GuidHash
		System.Int32 local19 = abilityId3.GuidHash

		[instruction error - managed method being called is null]

		if (abilityId2 != 0)
            goto INSN_18254CB3C
        endif
		  = data.
		ulong local20 = 0
		System.Single remainingCooldown = data.RemainingCooldown

		if (remainingCooldown <= local20)
            goto INSN_18254C827
        endif
		System.Boolean local23 =  == 0

		INSN_18254C827:
		ulong local24 = 0

		if ( == local24)
            goto INSN_18254C87B
        endif

		if ( == local24)
            goto INSN_18254C87B
        endif

		System.Single value = data.Value
		remainingCooldown = value

		System.Single value2 = data.Value

		if (remainingCooldown <= value2)
            goto INSN_18254C873
        endif

		if (local23 != False)
            goto INSN_18254C873
        endif

		INSN_18254C873:
		ulong local27 = 0
		System.Single remainingCooldown2 = data.RemainingCooldown

		INSN_18254C87B:

		if (local23 == False)
            goto INSN_18254C943
        endif

		if (remainingCooldown2 <= 1)
            goto INSN_18254C8DC
        endif
		value2 = remainingCooldown2

		System.Int32 int32 = UnityEngine.Mathf.CeilToInt(value2) //(Single f)
		ulong local32 = 0

		System.String string = CachedStrings.Standard(int32, local32) //(Int32 value, Boolean cacheIfMissing)

		INSN_18254C8DC:
		ulong local35 = 0

		System.String string2 = CachedStrings.DecimalN1(remainingCooldown2, local35) //(Single value, Boolean cacheIfMissing)
		UnityEngine.UI.Image cooldownFillImage = this.CooldownFillImage

		StunShared.UI.UIHelper.SetFillAmount(cooldownFillImage, remainingCooldown2) //(Image image, Single fillAmount)
		System.Single maxCooldown = data.MaxCooldown

		INSN_18254C943:

		if (local27 != 0)
            goto INSN_18254C96C
        endif

		UnityEngine.Color white = UnityEngine.Color.white

		INSN_18254C96C:

		System.Single value3 = data.Value

		System.Int32 int322 = UnityEngine.Mathf.FloorToInt(value3) //(Single f)
		ulong local46 = 0

		System.String string3 = CachedStrings.Standard(int322, local46) //(Int32 value, Boolean cacheIfMissing)

		if ( == 0)
            goto INSN_18254CA31
        endif

		System.Int32 value4 = .Value
		ulong local52 = 0

		System.String string4 = CachedStrings.Standard(value4, local52) //(Int32 value, Boolean cacheIfMissing)

		INSN_18254CA31:

		if ( == 0)
            goto INSN_18254CA4A
        endif
		UnityEngine.UI.Image chargesCooldownImage = this.ChargesCooldownImage

		StunShared.UI.UIHelper.SetFillAmount(chargesCooldownImage, 1) //(Image image, Single fillAmount)

		INSN_18254CA4A:
		UnityEngine.UI.Image chargeUpFillImage = this.ChargeUpFillImage
		ulong local58 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(chargeUpFillImage, local58) //(Object x, Object y)

		if (boolean == False)
            goto INSN_18254CAD1
        endif
		  = data.

		if (boolean == False)
            goto INSN_18254CAD1
        endif
		UnityEngine.UI.Image chargeUpFillImage2 = this.ChargeUpFillImage

		System.Single value5 = .Value

		StunShared.UI.UIHelper.SetFillAmount(chargeUpFillImage2, value5) //(Image image, Single fillAmount)

		INSN_18254CAD1:
		ProjectM.InputFlag modifierKeybind = data.ModifierKeybind

		this.UpdateState()
		return

		INSN_18254CB3C:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarEntry
	System.Void UpdateState(ProjectM.UI.AbilityBarEntry/UIState& newState, ProjectM.InputSystem inputSystem)
		System.Int32 cachedInputVersion = this._CurrentUIState.CachedInputVersion
		ulong local4 = 0

		if (newState.CachedInputVersion == cachedInputVersion)
		    ProjectM.InputFlag keyBind = this._CurrentUIState.KeyBind

		    if (newState.KeyBind == keyBind)
		        ProjectM.InputFlag modifierKeybind = this._CurrentUIState.ModifierKeybind

		        if (newState.ModifierKeybind == modifierKeybind)
                    goto INSN_18254CD6C
                endif
		    endif
            
		    ProjectM.InputFlag keyBind2 = newState.KeyBind

		    inputSystem.GetKeyInputMap(keyBind2, local4, local4, local8) //(InputFlag input, String& inputText, Sprite& inputIcon, Boolean primary)
		    ProjectM.InputFlag modifierKeybind2 = newState.ModifierKeybind

		    inputSystem.GetKeyInputMap(modifierKeybind2, local4, local4, local10) //(InputFlag input, String& inputText, Sprite& inputIcon, Boolean primary)
		    UnityEngine.UI.Image keybindImage = this.KeybindImage
		    ulong local13 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(keybindImage, local13) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_18254CCBC
            endif
		    UnityEngine.UI.Image keybindImage2 = this.KeybindImage

		    keybindImage2.sprite = local4
		    UnityEngine.UI.Image keybindImage3 = this.KeybindImage

		    UnityEngine.GameObject gameObject = keybindImage3.gameObject
		    ulong local21 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local4, local21) //(Object x, Object y)

		    StunShared.UI.UIHelper.SetActive(gameObject, boolean2) //(GameObject gameObject, Boolean isActive)

		    INSN_18254CCBC:
		    TMPro.TextMeshProUGUI keybindText = this.KeybindText
		    ulong local26 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(keybindText, local26) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18254CD6C
            endif
		    TMPro.TextMeshProUGUI keybindText2 = this.KeybindText

		    keybindText2.text = local4
		    TMPro.TextMeshProUGUI keybindText3 = this.KeybindText

		    UnityEngine.GameObject gameObject2 = keybindText3.gameObject
		    ulong local33 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Equality(local4, local33) //(Object x, Object y)

		    StunShared.UI.UIHelper.SetActive(gameObject2, boolean4) //(GameObject gameObject, Boolean isActive)

		    INSN_18254CD6C:
		    UnityEngine.Sprite abilityIconImageSprite = newState.AbilityIconImageSprite
		    UnityEngine.Sprite abilityIconImageSprite2 = this._CurrentUIState.AbilityIconImageSprite

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality(abilityIconImageSprite, abilityIconImageSprite2) //(Object x, Object y)

		    if (boolean5 == False)
                goto INSN_18254CDC0
            endif
		    UnityEngine.UI.Image abilityIconImage = this.AbilityIconImage
		    UnityEngine.Sprite abilityIconImageSprite3 = newState.AbilityIconImageSprite

		    abilityIconImage.sprite = abilityIconImageSprite3

		    INSN_18254CDC0:

		    System.Boolean boolean6 = UnityEngine.Object.op_Inequality()

		    if (boolean6 == False)
                goto INSN_18254CE2D
            endif
		    UnityEngine.UI.Image abilityIconImage2 = this.AbilityIconImage

		    abilityIconImage2.set_material()

		    INSN_18254CE2D:
		    System.Boolean abilityIconImageActive = this._CurrentUIState.AbilityIconImageActive

		    if (newState.AbilityIconImageActive == abilityIconImageActive)
                goto INSN_18254CE65
            endif
		    UnityEngine.UI.Image abilityIconImage3 = this.AbilityIconImage

		    UnityEngine.GameObject gameObject3 = abilityIconImage3.gameObject
		    System.Boolean abilityIconImageActive2 = newState.AbilityIconImageActive

		    gameObject3.SetActive(abilityIconImageActive2) //(Boolean value)

		    INSN_18254CE65:
		    System.String cooldownText = this._CurrentUIState.CooldownText
		    System.String cooldownText2 = newState.CooldownText

		    System.Boolean boolean7 = System.String.op_Inequality(cooldownText2, cooldownText) //(String a, String b)

		    if (boolean7 == False)
                goto INSN_18254CE9D
            endif
		    TMPro.TextMeshProUGUI cooldownText3 = this.CooldownText
		    System.String cooldownText4 = newState.CooldownText

		    cooldownText3.text = cooldownText4

		    INSN_18254CE9D:
		    UnityEngine.Color cooldownTextColor = this._CurrentUIState.CooldownTextColor
		    UnityEngine.Color cooldownTextColor2 = newState.CooldownTextColor

		    System.Boolean boolean8 = UnityEngine.Color.op_Inequality(cooldownTextColor2, cooldownTextColor) //(Color lhs, Color rhs)

		    if (boolean8 == False)
                goto INSN_18254CEF3
            endif
		    TMPro.TextMeshProUGUI cooldownText5 = this.CooldownText
		    UnityEngine.Color cooldownTextColor3 = newState.CooldownTextColor

		    cooldownText5.color = cooldownTextColor3

		    INSN_18254CEF3:
		    System.Boolean cooldownTextActive = this._CurrentUIState.CooldownTextActive

		    if (newState.CooldownTextActive == cooldownTextActive)
                goto INSN_18254CF2B
            endif
		    TMPro.TextMeshProUGUI cooldownText6 = this.CooldownText

		    UnityEngine.GameObject gameObject4 = cooldownText6.gameObject
		    System.Boolean cooldownTextActive2 = newState.CooldownTextActive

		    gameObject4.SetActive(cooldownTextActive2) //(Boolean value)

		    INSN_18254CF2B:
		    System.Boolean cooldownFillImageActive = this._CurrentUIState.CooldownFillImageActive

		    if (newState.CooldownFillImageActive == cooldownFillImageActive)
                goto INSN_18254CF63
            endif
		    UnityEngine.UI.Image cooldownFillImage = this.CooldownFillImage

		    UnityEngine.GameObject gameObject5 = cooldownFillImage.gameObject
		    System.Boolean cooldownFillImageActive2 = newState.CooldownFillImageActive

		    gameObject5.SetActive(cooldownFillImageActive2) //(Boolean value)

		    INSN_18254CF63:
		    System.Boolean manaFillImageActive = this._CurrentUIState.ManaFillImageActive

		    if (newState.ManaFillImageActive == manaFillImageActive)
                goto INSN_18254CF9B
            endif
		    UnityEngine.UI.Image manaFillImage = this.ManaFillImage

		    UnityEngine.GameObject gameObject6 = manaFillImage.gameObject
		    System.Boolean manaFillImageActive2 = newState.ManaFillImageActive

		    gameObject6.SetActive(manaFillImageActive2) //(Boolean value)

		    INSN_18254CF9B:
		    System.String chargesText = this._CurrentUIState.ChargesText
		    System.String chargesText2 = newState.ChargesText

		    System.Boolean boolean9 = System.String.op_Inequality(chargesText2, chargesText) //(String a, String b)

		    if (boolean9 == False)
                goto INSN_18254CFD3
            endif
		    TMPro.TextMeshProUGUI chargesText3 = this.ChargesText
		    System.String chargesText4 = newState.ChargesText

		    chargesText3.text = chargesText4

		    INSN_18254CFD3:
		    System.Boolean chargesTextActive = this._CurrentUIState.ChargesTextActive

		    if (newState.ChargesTextActive == chargesTextActive)
                goto INSN_18254D00B
            endif
		    TMPro.TextMeshProUGUI chargesText5 = this.ChargesText

		    UnityEngine.GameObject gameObject7 = chargesText5.gameObject
		    System.Boolean chargesTextActive2 = newState.ChargesTextActive

		    gameObject7.SetActive(chargesTextActive2) //(Boolean value)

		    INSN_18254D00B:
		    System.Boolean chargesCooldownImageActive = this._CurrentUIState.ChargesCooldownImageActive

		    if (newState.ChargesCooldownImageActive == chargesCooldownImageActive)
                goto INSN_18254D043
            endif
		    UnityEngine.UI.Image chargesCooldownImage = this.ChargesCooldownImage

		    UnityEngine.GameObject gameObject8 = chargesCooldownImage.gameObject
		    System.Boolean chargesCooldownImageActive2 = newState.ChargesCooldownImageActive

		    gameObject8.SetActive(chargesCooldownImageActive2) //(Boolean value)

		    INSN_18254D043:
		    UnityEngine.UI.Image chargeUpFillImage = this.ChargeUpFillImage
		    ulong local102 = 0

		    System.Boolean boolean10 = UnityEngine.Object.op_Inequality(chargeUpFillImage, local102) //(Object x, Object y)

		    if (boolean10 == False)
                goto INSN_18254D0B0
            endif
		    System.Boolean chargeUpFillImageActive = this._CurrentUIState.ChargeUpFillImageActive

		    if (newState.ChargeUpFillImageActive == chargeUpFillImageActive)
                goto INSN_18254D0B0
            endif
		    UnityEngine.UI.Image chargeUpFillImage2 = this.ChargeUpFillImage

		    UnityEngine.GameObject gameObject9 = chargeUpFillImage2.gameObject
		    System.Boolean chargeUpFillImageActive2 = newState.ChargeUpFillImageActive

		    gameObject9.SetActive(chargeUpFillImageActive2) //(Boolean value)

		    INSN_18254D0B0:
		    System.Boolean gameObjectActive = this._CurrentUIState.GameObjectActive

		    if (newState.GameObjectActive == gameObjectActive)
                goto INSN_18254D0DA
            endif

		    UnityEngine.GameObject gameObject10 = base.gameObject
		    System.Boolean gameObjectActive2 = newState.GameObjectActive

		    gameObject10.SetActive(gameObjectActive2) //(Boolean value)

		    INSN_18254D0DA:
		    this._CurrentUIState = constant92
		    System.String chargesText6 = newState.ChargesText
		    this._CurrentUIState = chargesText6
		    UnityEngine.Color cooldownTextColor4 = newState.CooldownTextColor
		    this._CurrentUIState = cooldownTextColor4
		    ProjectM.InputFlag modifierKeybind3 = newState.ModifierKeybind
		    this._CurrentUIState = modifierKeybind3
		    System.Int32 cachedInputVersion2 = newState.CachedInputVersion
		    this._CurrentUIState = cachedInputVersion2
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarEntry
	System.Void .ctor()

		base..ctor()
		return


