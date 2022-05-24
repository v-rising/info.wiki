Type: ResearchEntry


	Generated Pseudocode:

	Declaring Type: ResearchEntry
	static System.Void RefreshData(ResearchEntry entry, ResearchEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> parent, System.Boolean isBloodAltar)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		  = data.
		StunLocalization.LocalizedKeyValue[] values = data.Desc.Values
		System.Int32 int32 = data.Desc._LocalizationGUID._c
		System.Collections.Generic.List`1<CostData> requirements = data.Requirements
		System.Boolean neverShowQuestionmarkResearch = data.NeverShowQuestionmarkResearch
		UnityEngine.Sprite itemSprite = data.ItemSprite
		UnityEngine.UI.Image itemIcon = entry.ItemIcon

		StunShared.UI.UIHelper.SetSprite(itemIcon, itemSprite) //(Image image, Sprite sprite)
		entry.UpdatedData = constant13
		  = data.
		entry. = neverShowQuestionmarkResearch
		StunLocalization.LocalizedKeyValue[] values2 = data.Desc.Values
		entry.UpdatedData.Desc.Values = values2
		System.Int32 int322 = data.Desc._LocalizationGUID._c
		entry.UpdatedData.Desc._LocalizationGUID._c = int322
		UnityEngine.Sprite itemSprite2 = data.ItemSprite
		entry.UpdatedData.ItemSprite = itemSprite2
		System.Collections.Generic.List`1<CostData> requirements2 = data.Requirements
		entry.UpdatedData.Requirements = requirements2
		System.Boolean neverShowQuestionmarkResearch2 = data.NeverShowQuestionmarkResearch
		entry.UpdatedData.NeverShowQuestionmarkResearch = neverShowQuestionmarkResearch2
		  = data.
		StunLocalization.LocalizedKeyValue[] values3 = data.Desc.Values
		System.Int32 int323 = data.Desc._LocalizationGUID._c
		UnityEngine.Sprite itemSprite3 = data.ItemSprite
		System.Collections.Generic.List`1<CostData> requirements3 = data.Requirements
		System.Boolean neverShowQuestionmarkResearch3 = data.NeverShowQuestionmarkResearch
		entry.EntryId = local21
		UnityEngine.UI.Image itemIcon2 = entry.ItemIcon

		if (constant16 == 0)
		      = data.
		    StunLocalization.LocalizedKeyValue[] values4 = data.Desc.Values
		    System.Int32 int324 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite4 = data.ItemSprite
		    System.Boolean neverShowQuestionmarkResearch4 = data.NeverShowQuestionmarkResearch

		    if (local21 == 3)
		    else

		        UnityEngine.Color white = UnityEngine.Color.white
		    endif
            

		    itemIcon2.set_color()
		      = data.
		    StunLocalization.LocalizedKeyValue[] values5 = data.Desc.Values
		    System.Int32 int325 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite5 = data.ItemSprite
		    System.Collections.Generic.List`1<CostData> requirements4 = data.Requirements
		    System.Boolean neverShowQuestionmarkResearch5 = data.NeverShowQuestionmarkResearch
		    UnityEngine.UI.Image selected = entry.Selected

		    if (constant26 != 0)
                goto INSN_182740B33
            endif
		      = data.
		    StunLocalization.LocalizedKeyValue[] values6 = data.Desc.Values
		    System.Int32 int326 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite6 = data.ItemSprite
		    System.Boolean neverShowQuestionmarkResearch6 = data.NeverShowQuestionmarkResearch

		    if (constant26 == 4)
                goto INSN_182740B21
            endif

		    INSN_182740B21:

		    INSN_182740B33:
		    UnityEngine.Color color_Selected = entry.Color_Selected

		    selected.color = color_Selected
		      = data.
		    StunLocalization.LocalizedKeyValue[] values7 = data.Desc.Values
		    System.Int32 int327 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite7 = data.ItemSprite
		    System.Boolean neverShowQuestionmarkResearch7 = data.NeverShowQuestionmarkResearch

		    if (constant33 == 6)
                goto INSN_182740C53
            endif
		      = data.
		    StunLocalization.LocalizedKeyValue[] values8 = data.Desc.Values
		    System.Int32 int328 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite8 = data.ItemSprite
		    System.Boolean neverShowQuestionmarkResearch8 = data.NeverShowQuestionmarkResearch

		    if (constant33 != 3)
                goto INSN_182740C87
            endif
		    UnityEngine.UI.Image treeLine = entry.TreeLine
		    ulong local68 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(treeLine, local68) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_182740C87
            endif

		    INSN_182740C53:
		    UnityEngine.UI.Image selected2 = entry.Selected
		    UnityEngine.Color color_Restricted = entry.Color_Restricted

		    selected2.color = color_Restricted

		    INSN_182740C87:
		      = data.
		    StunLocalization.LocalizedKeyValue[] values9 = data.Desc.Values
		    System.Int32 int329 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite9 = data.ItemSprite
		    System.Collections.Generic.List`1<CostData> requirements5 = data.Requirements
		    System.Boolean neverShowQuestionmarkResearch9 = data.NeverShowQuestionmarkResearch

		    if (constant49 == 0)
                goto INSN_182740DEE
            endif
		    UnityEngine.UI.Image selected3 = entry.Selected

		    UnityEngine.Color color = .color
		    UnityEngine.UI.Image selected4 = entry.Selected

		    UnityEngine.Color color2 = .color
		    UnityEngine.UI.Image selected5 = entry.Selected

		    UnityEngine.Color color3 = .color
		    ulong local85 = 0

		    [instruction error - managed method being called is null]

		    selected3.color = local85

		    INSN_182740DEE:
		    UnityEngine.UI.Image treeLine2 = entry.TreeLine
		    ulong local89 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(treeLine2, local89) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_182740E80
            endif
		    UnityEngine.UI.Image treeLine3 = entry.TreeLine
		    UnityEngine.UI.Image selected6 = entry.Selected

		    UnityEngine.Color color4 = .color

		    treeLine3.set_color()

		    INSN_182740E80:
		      = data.
		    StunLocalization.LocalizedKeyValue[] values10 = data.Desc.Values
		    System.Int32 int3210 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite10 = data.ItemSprite
		    System.Boolean neverShowQuestionmarkResearch10 = data.NeverShowQuestionmarkResearch

		    if (color4 == 0)
                goto INSN_182741115
            endif
		      = data.
		    StunLocalization.LocalizedKeyValue[] values11 = data.Desc.Values
		    System.Int32 int3211 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite11 = data.ItemSprite
		    System.Boolean neverShowQuestionmarkResearch11 = data.NeverShowQuestionmarkResearch

		    if (color4 == 5)
                goto INSN_1827410FF
            endif
		      = data.
		    StunLocalization.LocalizedKeyValue[] values12 = data.Desc.Values
		    System.Int32 int3212 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite12 = data.ItemSprite
		    System.Boolean neverShowQuestionmarkResearch12 = data.NeverShowQuestionmarkResearch

		    if (color4 == 1)
                goto INSN_1827410E9
            endif
		      = data.
		    StunLocalization.LocalizedKeyValue[] values13 = data.Desc.Values
		    System.Int32 int3213 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite13 = data.ItemSprite
		    System.Boolean neverShowQuestionmarkResearch13 = data.NeverShowQuestionmarkResearch

		    if (color4 != 2)
                goto INSN_182741141
            endif
		    LocalizedText statusText = entry.StatusText
		    StunLocalization.LocalizationKey lKey_Queued = entry.LKey_Queued
		    StunLocalization.LocalizedKeyValue[] local121 = new StunLocalization.LocalizedKeyValue[0]
		      = data.
		    StunLocalization.LocalizedKeyValue[] values14 = data.Desc.Values
		    System.Int32 int3214 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite14 = data.ItemSprite
		    System.Collections.Generic.List`1<CostData> requirements6 = data.Requirements

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    local121[0] = constant101
		    local121[0] = local130
		    local121[0] = local131
		    System.Type _ValueType = localizedKeyValue._ValueType
		    local121[0] = _ValueType

		    statusText.Set(lKey_Queued, local121) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)

		    INSN_1827410E9:
		    LocalizedText statusText2 = entry.StatusText

		    INSN_1827410FF:
		    LocalizedText statusText3 = entry.StatusText

		    INSN_182741115:
		    LocalizedText statusText4 = entry.StatusText
		    StunLocalization.LocalizationKey lKey_Available = entry.LKey_Available

		    statusText4.Set(lKey_Available) //(LocalizationKey localizationKey)

		    INSN_182741141:
		      = data.
		    StunLocalization.LocalizedKeyValue[] values15 = data.Desc.Values
		    System.Int32 int3215 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite15 = data.ItemSprite
		    System.Boolean neverShowQuestionmarkResearch14 = data.NeverShowQuestionmarkResearch

		    if (data.Requirements == local6)
                goto INSN_1827412C2
            endif
		      = data.
		    StunLocalization.LocalizedKeyValue[] values16 = data.Desc.Values
		    System.Int32 int3216 = data.Desc._LocalizationGUID._c
		    UnityEngine.Sprite itemSprite16 = data.ItemSprite
		    System.Boolean neverShowQuestionmarkResearch15 = data.NeverShowQuestionmarkResearch
		    System.Collections.Generic.List`1<CostData> requirements7 = data.Requirements

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		    T current = enumerator.current
		      = enumerator.

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_18274126C
            endif

		    if ( != 0)
                goto INSN_182741240
            endif
		    ulong local159 = 0

		    INSN_18274126C:

		    .Dispose()

		    if (local160 != 0)
                goto INSN_182741416
            endif

		    INSN_1827412C2:

		    UnityEngine.GameObject gameObject = .gameObject

		    if (constant119 == 0)
                goto INSN_1827412EE
            endif

		    INSN_1827412EE:

		    if (gameObject == 5)
                goto INSN_18274132D
            endif

		    if (gameObject == 0)
                goto INSN_18274132D
            endif

		    INSN_18274132D:

		    StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)

		    UnityEngine.GameObject gameObject2 = gameObject.gameObject

		    if (constant119 != 0)
                goto INSN_182741378
            endif

		    if (local159 != 0)
                goto INSN_182741378
            endif

		    if (gameObject2 != 3)
                goto INSN_182741378
            endif
		    System.Boolean local168 = "{il2cpp field on {'constant120' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x60}" == local159

		    INSN_182741378:

		    StunShared.UI.UIHelper.SetActive(gameObject2, local168) //(GameObject gameObject, Boolean isActive)

		    StunShared.UI.UIHelper.SetActive<LocalizedText>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ResearchEntry
	System.Void .ctor()

		base..ctor()
		return


