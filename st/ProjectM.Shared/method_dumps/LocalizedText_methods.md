Type: LocalizedText


	Generated Pseudocode:

	Declaring Type: LocalizedText
	TMPro.TextMeshProUGUI get_Text()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		return Text



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void set_Text(TMPro.TextMeshProUGUI value)
		this.<Text>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void Awake()

		this.VerifyTextExists()

		if (this._HasTextBeenSet == False)
		    StunLocalization.LocalizationKey localizationKey = this.LocalizationKey

		    this.Set(localizationKey) //(LocalizationKey localizationKey)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void VerifyTextExists()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(Text, local3) //(Object x, Object y)

		if (boolean != False)

		    TMPro.TextMeshProUGUI component = base.GetComponent<TMPro.TextMeshProUGUI>()
		    this.<Text>k__BackingField = component
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void SetColor(UnityEngine.Color color)

		this.VerifyTextExists()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(Text, local5) //(Object x, Object y)

		if (boolean != False)
		    TMPro.TextMeshProUGUI Text2 = this.<Text>k__BackingField

		    UnityEngine.Color color = .color

		    System.Boolean boolean2 = UnityEngine.Color.op_Inequality()

		    if (boolean2 != False)
		        TMPro.TextMeshProUGUI Text3 = this.<Text>k__BackingField

		        Text3.set_color()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void SetFontSize(System.Int32 fontSize)

		this.VerifyTextExists()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(Text, local5) //(Object x, Object y)

		if (boolean != False)
		    TMPro.TextMeshProUGUI Text2 = this.<Text>k__BackingField

		    if (Text2 != 0)

		        Text2.fontSize = local5
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: LocalizedText
	UnityEngine.Color GetColor()

		il2cppMethodInfo.VerifyTextExists()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean == False)
		    ulong local5 = 0
		    this. = local5
		    return this
		endif
        

		System.Object object = .System.IConvertible.ToType()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.String GetText()

		this.VerifyTextExists()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(Text, local4) //(Object x, Object y)

		if (boolean == False)
		    ulong local6 = 0
		    return local6
		endif
        
		TMPro.TextMeshProUGUI Text2 = this.<Text>k__BackingField

		System.Single flexibleWidth = Text2.flexibleWidth
		return constant12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void SetFontMaterial(UnityEngine.Material material)

		this.VerifyTextExists()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(Text, local5) //(Object x, Object y)

		if (boolean != False)
		    TMPro.TextMeshProUGUI Text2 = this.<Text>k__BackingField

		    Text2.fontMaterial = material
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void ForceSet(System.String text)

		this.VerifyTextExists()
		this._LocalizedString.<IsModified>k__BackingField = False
		this._LocalizedString = text

		[instruction error - managed method being called is null]
		this._LocalizedString._LocalizationGUID = 
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(Text, local6) //(Object x, Object y)

		if (boolean != False)
		    TMPro.TextMeshProUGUI Text2 = this.<Text>k__BackingField

		    System.String text = Text2.text

		    System.Boolean boolean2 = System.String.op_Inequality(text, text) //(String a, String b)

		    if (boolean2 != False)
		        TMPro.TextMeshProUGUI Text3 = this.<Text>k__BackingField
		        this._TextHasBeenModified = True

		        Text3.text = text
		    endif
            
		    this._HasTextBeenSet = True
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void Set(StunLocalization.LocalizedString localizedString)

		this.VerifyTextExists()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(Text, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID
		    StunLocalization.LocalizedString _LocalizedString = this._LocalizedString
		    ProjectM.AssetGuid _LocalizationGUID2 = this._LocalizedString._LocalizationGUID

		    System.Boolean boolean2 = .Equals(_LocalizedString) //(LocalizedString other)

		    if (boolean2 == False)
		        ProjectM.AssetGuid _LocalizationGUID3 = localizedString._LocalizationGUID
		        this._LocalizedString = constant14
		        this._LocalizedString._LocalizationGUID = _LocalizationGUID3

		        this.UpdateText()
		    endif
            
		    this._HasTextBeenSet = True
		    return



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void Set(StunLocalization.LocalizationKey localizationKey, StunLocalization.LocalizedKeyValue[] keyValues)
		this.LocalizationKey = constant4

		this.VerifyTextExists()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(Text, local6) //(Object x, Object y)

		if (boolean != False)

		    System.Boolean boolean2 = .Set()

		    if (boolean2 != False)

		        this.UpdateText()
		    endif
            
		    this._HasTextBeenSet = True
		    return



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void SetKeyValue(StunLocalization.LocalizedKeyValue keyValue)

		this.VerifyTextExists()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(Text, local5) //(Object x, Object y)

		if (boolean != False)
		    System.String format = keyValue.IntValue.Format
		    System.String format2 = keyValue.FloatValue.Format
		    System.Type _ValueType = keyValue._ValueType

		    System.Boolean boolean2 = .AddValue()

		    if (boolean2 != False)
		        TMPro.TextMeshProUGUI Text2 = this.<Text>k__BackingField
		        this._IsForceSet = False

		        Text2.set_text()
		        this._TextHasBeenModified = True
		        System.Int32 Version = StunLocalization.Localization.<Version>k__BackingField
		        this.LocalizationVersion = Version
		    endif
            
		    this._HasTextBeenSet = True
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void Set(StunLocalization.LocalizationKey localizationKey)
		this.LocalizationKey = constant4

		this.VerifyTextExists()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(Text, local5) //(Object x, Object y)

		if (boolean != False)
		    this._LocalizedString.<IsModified>k__BackingField = False
		    ProjectM.AssetGuid _LocalizationGUID = this._LocalizedString._LocalizationGUID

		    System.Boolean boolean2 = ProjectM.AssetGuid.op_Inequality()

		    if (boolean2 != False)
		        ulong local11 = 0
		        this._LocalizedString._LocalizationGUID = constant18
		        StunLocalization.LocalizedKeyValue[] local12 = new StunLocalization.LocalizedKeyValue[local11]
		        this._LocalizedString.Values = local12
		        this._LocalizedString.<IsModified>k__BackingField = True
		    endif
            
		    System.Boolean IsModified = this._LocalizedString.<IsModified>k__BackingField

		    if (IsModified == False)
                goto INSN_180DB850D
            endif

		    .RebuildText()
		    System.Boolean IsModified2 = this._LocalizedString.<IsModified>k__BackingField

		    if (IsModified2 == False)
                goto INSN_180DB850D
            endif

		    this.UpdateText()
		endif
        
		this._HasTextBeenSet = True
		return



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void UpdateText()
		this._IsForceSet = False
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField

		Text.set_text()
		this._TextHasBeenModified = True
		System.Int32 Version = StunLocalization.Localization.<Version>k__BackingField
		this.LocalizationVersion = Version
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void LateUpdate()
		TMPro.TextMeshProUGUI Text = this.<Text>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(Text, local3) //(Object x, Object y)

		if (boolean != False)

		    TMPro.TextMeshProUGUI component = base.GetComponent<TMPro.TextMeshProUGUI>()
		    this.<Text>k__BackingField = component
		    StunLocalization.LocalizationKey localizationKey = this.LocalizationKey

		    this.Set(localizationKey) //(LocalizationKey localizationKey)
		endif
        
		System.Int32 localizationVersion = this.LocalizationVersion

		if (this._IsForceSet != False)
            goto INSN_180DB7E47
        endif
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizedString._LocalizationGUID

		[instruction error - managed method being called is null]

		System.Boolean boolean2 = ProjectM.AssetGuid.op_Inequality()

		if (boolean2 == False)
            goto INSN_180DB7E47
        endif

		.RebuildText()
		TMPro.TextMeshProUGUI Text2 = this.<Text>k__BackingField
		this._IsForceSet = False

		Text2.set_text()
		this._TextHasBeenModified = True
		System.Int32 Version = StunLocalization.Localization.<Version>k__BackingField
		this.LocalizationVersion = Version

		INSN_180DB7E47:

		if (this.SetRectSizeToTextSize == False)
            goto INSN_180DB7E8C
        endif

		if (this._TextHasBeenModified == False)
            goto INSN_180DB7E8C
        endif

		UnityEngine.RectTransform rect = base.Rect

		UnityEngine.RectTransform rect2 = base.Rect
		ulong local23 = 0

		System.Single preferredSize = UnityEngine.UI.LayoutUtility.GetPreferredSize(rect2, local23) //(RectTransform rect, Int32 axis)
		ulong local26 = 0

		rect.SetSizeWithCurrentAnchors(local26, preferredSize) //(Axis axis, Single size)

		INSN_180DB7E8C:
		this._TextHasBeenModified = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void OnValidate()
		StunLocalization.LocalizationKey localizationKey = this.LocalizationKey

		this.Set(localizationKey) //(LocalizationKey localizationKey)
		return



	Generated Pseudocode:

	Declaring Type: LocalizedText
	System.Void .ctor()
		this._TextHasBeenModified = True

		base..ctor()
		return


