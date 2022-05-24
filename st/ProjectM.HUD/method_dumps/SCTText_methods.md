Type: SCTText


	Generated Pseudocode:

	Declaring Type: SCTText
	System.Void InitializeUI()

		UnityEngine.RectTransform component = base.GetComponent<UnityEngine.RectTransform>()
		this.RectMain = component
		TMPro.TextMeshProUGUI text = this.Text

		UnityEngine.RectTransform component2 = text.GetComponent<UnityEngine.RectTransform>()
		this.RectText = component2

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		this._ValueKeyValue = constant15
		System.String format = localizedKeyValue.IntValue.Format
		this._ValueKeyValue = format
		System.String format2 = localizedKeyValue.FloatValue.Format
		this._ValueKeyValue = format2
		System.Type _ValueType = localizedKeyValue._ValueType
		this._ValueKeyValue = _ValueType

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		this._SourceTypeKeyValue = constant20
		System.String format3 = localizedKeyValue2.IntValue.Format
		this._SourceTypeKeyValue = format3
		System.String format4 = localizedKeyValue2.FloatValue.Format
		this._SourceTypeKeyValue = format4
		System.Type _ValueType2 = localizedKeyValue2._ValueType
		this._SourceTypeKeyValue = _ValueType2
		this._Initialized = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SCTText
	System.Void RefreshData(ProjectM.UI.SCT_Type type, ProjectM.UI.ScrollingCombatTextParentMapper/EntryData data)
		ulong local3 = 0

		if (this._Initialized != local3)
		    System.Int64 local4 = 5
		    System.Single normalizedTime = data.NormalizedTime
		    type. = constant7
		    type. = normalizedTime
		    type. = constant7
		    type. = normalizedTime
		    type. = constant7
		    type. = normalizedTime
		    type. = constant7
		    type. = normalizedTime

		    if (this._Initialized == local3)
		        type. = constant7
		        type.m_CachedPtr = normalizedTime
		        type.Color = constant7
		        type.LifeTime = normalizedTime
		        type.Suffix = constant7
		        type.Font = normalizedTime
		        type.FormatKey = local4
		        ulong local6 = 0
		        type. = local4
		        ProjectM.UI.SCT_Type bloodTypeChange = this.BloodTypeChange
		        UnityEngine.RectTransform rectMain = this.RectMain
		        System.Single normalizedTime2 = data.NormalizedTime
		        type. = constant9
		        type. = normalizedTime2
		        type. = constant9
		        type. = normalizedTime2
		        type. = constant9
		        type. = normalizedTime2
		        type. = constant9
		        type. = normalizedTime2

		        if (constant7 != local6)
                    goto INSN_180F23BC0
                endif
		        type. = constant9
		        type.m_CachedPtr = normalizedTime2
		        type.Color = constant9
		        type.LifeTime = normalizedTime2
		        type.Suffix = constant9
		        type.Font = normalizedTime2
		        type.FormatKey = local4
		        type. = local4
		        System.Single normalizedTime3 = data.NormalizedTime
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant12
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime3
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant12
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime3
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant12
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime3
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant12
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime3

		        if (constant7 != local6)
                    goto INSN_180F23C60
                endif
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant12
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime3
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant12
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime3
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant12
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime3
		        data.SourceTypeText.bytes.offset0016.byte0014 = local4
		        data.SourceTypeText.bytes.offset0016.byte0014 = local4

		        rectMain.set_anchoredPosition()
		        ProjectM.UI.SCT_Motion motion = bloodTypeChange.Motion

		        if (motion.Motion == 1)
                    goto INSN_180F23EB5
                endif
		        System.Single normalizedTime4 = data.NormalizedTime
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant20
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime4
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant20
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime4
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant20
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime4
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant20
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime4

		        if (motion != 0)
                    goto INSN_180F23DE0
                endif
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant20
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime4
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant20
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime4
		        data.SourceTypeText.bytes.offset0016.byte0014 = constant20
		        data.SourceTypeText.bytes.offset0016.byte0014 = normalizedTime4
		        data.SourceTypeText.bytes.offset0016.byte0014 = local4
		        data.SourceTypeText.bytes.offset0016.byte0014 = local4

		        System.Single single = .Evaluate(normalizedTime4) //(Single t)
		        ProjectM.UI.FloatMinMax xPos_FromTo = motion.XPos_FromTo
		        System.Single single2 = xPos_FromTo.Max

		        System.Single single3 = StunShared.UI.UIHelper.ConvertTo2DPos(single2) //(Single height)
		        ProjectM.UI.SCT_Motion motion2 = bloodTypeChange.Motion

		        INSN_180F23EB5:

		        if (motion2.Motion == 2)
                    goto INSN_180F23FBB
                endif
		        System.Int32 128 = 128
		        System.Single normalizedTime5 = data.NormalizedTime

		        if (motion != 0)
                    goto INSN_180F23EE0
                endif

		        System.Single single4 = .Evaluate(normalizedTime5) //(Single t)
		        ProjectM.UI.FloatMinMax yPos_FromTo = motion.YPos_FromTo
		        single = single4
		        System.Single single5 = yPos_FromTo.Max

		        System.Single single6 = StunShared.UI.UIHelper.ConvertTo2DPos(single5) //(Single height)
		        ProjectM.UI.SCT_Motion motion3 = bloodTypeChange.Motion

		        INSN_180F23FBB:

		        if (motion3.Motion == 4)
                    goto INSN_180F240AB
                endif
		        System.Int32 128 = 128
		        System.Single normalizedTime6 = data.NormalizedTime

		        if (motion != 0)
                    goto INSN_180F23FE1
                endif

		        System.Single single7 = .Evaluate(normalizedTime6) //(Single t)
		        ProjectM.UI.FloatMinMax zPos_FromTo = motion.ZPos_FromTo
		        ProjectM.UI.SCT_Motion motion4 = bloodTypeChange.Motion

		        INSN_180F240AB:

		        if (motion4.Motion == 8)
                    goto INSN_180F2419B
                endif
		        System.Single normalizedTime7 = data.NormalizedTime

		        if (motion != 0)
                    goto INSN_180F240D1
                endif

		        System.Single single8 = .Evaluate(normalizedTime7) //(Single t)
		        ProjectM.UI.FloatMinMax scale_FromTo = motion.Scale_FromTo
		        ProjectM.UI.SCT_Motion motion5 = bloodTypeChange.Motion

		        INSN_180F2419B:

		        if (motion5.Motion == 16)
                    goto INSN_180F2428F
                endif
		        System.Single normalizedTime8 = data.NormalizedTime

		        if (motion != 0)
                    goto INSN_180F241C1
                endif

		        System.Single single9 = .Evaluate(normalizedTime8) //(Single t)
		        ProjectM.UI.FloatMinMax alpha_FromTo = motion.Alpha_FromTo
		        ProjectM.UI.SCT_Motion motion6 = bloodTypeChange.Motion

		        INSN_180F2428F:

		        if (motion6.Motion == 32)
                    goto INSN_180F24374
                endif
		        System.Single normalizedTime9 = data.NormalizedTime

		        if (motion != 0)
                    goto INSN_180F242C0
                endif

		        System.Single single10 = .Evaluate(normalizedTime9) //(Single t)
		        ProjectM.UI.SCT_Motion motion7 = bloodTypeChange.Motion
		        System.Single local53 = single10 * motion.Force

		        INSN_180F24374:

		        if (motion7.Motion == 64)
                    goto INSN_180F244EA
                endif
		        System.Single normalizedTime10 = data.NormalizedTime

		        if (motion != 0)
                    goto INSN_180F243A0
                endif

		        System.Single single11 = .Evaluate(normalizedTime10) //(Single t)

		        if (motion != 0)
                    goto INSN_180F24450
                endif

		        INSN_180F244EA:

		        [instruction error - managed method being called is null]

		        if (local4 == 0)
                    goto INSN_180F24884
                endif
		        System.Int32 128 = 128
		        System.Single normalizedTime11 = data.NormalizedTime

		        if (local4 != 0)
                    goto INSN_180F24510
                endif

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		        if (boolean != False)
                    goto INSN_180F24756
                endif

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty == False)
                    goto INSN_180F245F4
                endif

		        System.String string = data.ToString()

		        INSN_180F245F4:
		        StunLocalization.LocalizationKey formatKey = bloodTypeChange.FormatKey
		        System.Int32 128 = 128
		        System.Single normalizedTime12 = data.NormalizedTime

		        if (isEmpty != False)
                    goto INSN_180F24610
                endif

		        System.Boolean boolean2 = .UpdateValue(normalizedTime12) //(Single newValue)

		        System.String string2 = .ToString()

		        System.Boolean boolean3 = .UpdateValue<System.String>(string2) //(T newValue)

		        System.Boolean boolean4 = .Set()

		        INSN_180F24756:

		        if (isEmpty != False)
                    goto INSN_180F24760
                endif
		        System.Int64 local88 = 1
		        StunLocalization.LocalizedKeyValue[] local89 = new StunLocalization.LocalizedKeyValue[1]

		        System.String string3 = data.ToString()

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		        local89[0] = constant95
		        local89[0] = local95
		        System.String format = localizedKeyValue.FloatValue.Format
		        local89[0] = format
		        local89[0] = local97

		        System.Boolean boolean5 = .Set()

		        INSN_180F24884:

		        System.String string4 = .ToString()
		        UnityEngine.RectTransform rectText = this.RectText
		        System.Int32 128 = 128

		        if (local89.Length != 0)
                    goto INSN_180F248B0
                endif
		        System.Single normalizedTime13 = data.NormalizedTime

		        if (local89.Length != 0)
                    goto INSN_180F24950
                endif

		        [instruction error - managed method being called is null]
		          = normalizedTime13.

		        rectText.set_localPosition()
		        System.String suffix = bloodTypeChange.Suffix
		        System.String prefix = bloodTypeChange.Prefix
		        TMPro.TextMeshProUGUI text = this.Text

		        System.String string5 = System.String.Concat(prefix, string4, suffix) //(String str0, String str1, String str2)

		        text.text = string5
		        System.Single normalizedTime14 = data.NormalizedTime
		        string5. = constant112
		        string5. = normalizedTime14
		        string5. = constant112
		        string5. = normalizedTime14
		        string5. = constant112
		        string5. = normalizedTime14
		        string5. = constant112
		        string5. = normalizedTime14

		        if (text != 0)
                    goto INSN_180F24AE0
                endif
		        string5. = constant112
		        string5.m_stringLength = normalizedTime14
		        string5. = constant112
		        string5. = normalizedTime14
		        string5. = constant112
		        string5. = normalizedTime14
		        string5. = local4
		        string5. = local4

		        if (text != 0)
                    goto INSN_180F24CE6
                endif
		        System.Single normalizedTime15 = data.NormalizedTime
		        string5. = constant114
		        string5. = normalizedTime15
		        string5. = constant114
		        string5. = normalizedTime15
		        string5. = constant114
		        string5. = normalizedTime15
		        string5. = constant114
		        string5. = normalizedTime15

		        if (text != 0)
                    goto INSN_180F24B90
                endif
		        string5. = constant114
		        string5.m_stringLength = normalizedTime15
		        string5. = constant114
		        string5. = normalizedTime15
		        string5. = constant114
		        string5. = normalizedTime15
		        string5. = local4
		        string5. = local4

		        if (text != 0)
                    goto INSN_180F24CE6
                endif
		        System.Single normalizedTime16 = data.NormalizedTime
		        string5. = constant116
		        string5. = normalizedTime16
		        string5. = constant116
		        string5. = normalizedTime16
		        string5. = constant116
		        string5. = normalizedTime16
		        string5. = constant116
		        string5. = normalizedTime16

		        if (text != 0)
                    goto INSN_180F24C40
                endif
		        string5. = constant116
		        string5.m_stringLength = normalizedTime16
		        string5. = constant116
		        string5. = normalizedTime16
		        string5. = constant116
		        string5. = normalizedTime16
		        string5. = local4
		        string5. = local4

		        if (text != 0)
                    goto INSN_180F24CE6
                endif

		        INSN_180F24CE6:
		        System.Single normalizedTime17 = data.NormalizedTime
		        string5. = constant118
		        string5. = normalizedTime17
		        string5. = constant118
		        string5. = normalizedTime17
		        string5. = constant118
		        string5. = normalizedTime17
		        string5. = constant118
		        string5. = normalizedTime17

		        if (text != 0)
                    goto INSN_180F24D00
                endif
		        string5. = constant118
		        string5.m_stringLength = normalizedTime17
		        string5. = constant118
		        string5. = normalizedTime17
		        string5. = constant118
		        string5. = normalizedTime17
		        string5. = local4
		        string5. = local4
		        System.Single normalizedTime18 = data.NormalizedTime
		        string5. = constant120
		        string5. = normalizedTime18
		        string5. = constant120
		        string5. = normalizedTime18
		        string5. = constant120



	Generated Pseudocode:

	Declaring Type: SCTText
	System.Void .ctor()

		base..ctor()
		return


