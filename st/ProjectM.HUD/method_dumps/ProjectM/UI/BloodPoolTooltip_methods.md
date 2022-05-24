Type: BloodPoolTooltip


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodPoolTooltip
	System.Void InitializeTooltip(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem)
		this._EntityManager = entityManager
		this._GameDataSystem = gameDataSystem
		this._PrefabCollectionSystem = prefabCollectionSystem

		UnityEngine.GameObject gameObject = base.gameObject

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Transform parent = transform.parent
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local11) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Transform parent2 = transform.parent
		endif
        

		UnityEngine.RectTransform component = transform.GetComponent<UnityEngine.RectTransform>()
		this._CanvasRect = component

		UnityEngine.RectTransform rect = base.Rect

		ProjectM.UI.RectTransformExtensions.SetAnchor()

		UnityEngine.RectTransform rect2 = base.Rect
		System.Int32 7 = 7

		ProjectM.UI.RectTransformExtensions.SetPivot(rect2, 7) //(RectTransform source, PivotPresets preset)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodPoolTooltip
	System.Void OnEnable()
		this._BloodQuality = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodPoolTooltip
	System.Void SetAnchor(ProjectM.UI.AnchorPreset anchorPreset)
		System.Int32 local2 = anchorPreset.value__

		UnityEngine.RectTransform rect = base.Rect

		ProjectM.UI.RectTransformExtensions.SetAnchor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodPoolTooltip
	System.Void SetPivot(ProjectM.UI.PivotPresets pivotPresets)
		System.Int32 local2 = pivotPresets.value__

		UnityEngine.RectTransform rect = base.Rect

		ProjectM.UI.RectTransformExtensions.SetPivot()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodPoolTooltip
	UnityEngine.RectTransform FindMainParent(UnityEngine.GameObject gameObject)

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Transform parent = transform.parent
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local7) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Transform parent2 = transform.parent
		endif
        

		UnityEngine.RectTransform component = transform.GetComponent<UnityEngine.RectTransform>()
		return component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodPoolTooltip
	System.Boolean SetTooltip(UnityEngine.Vector3 position, ProjectM.UI.BloodBuffInfo bloodBuffInfo)

		UnityEngine.GameObject gameObject = base.gameObject
		System.Int64 local9 = 1

		StunShared.UI.UIHelper.SetActive(gameObject, local9) //(GameObject gameObject, Boolean isActive)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		System.Single single2 = position.z

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		if (boolean == False)

		    UnityEngine.RectTransform rect = base.Rect
		    ulong local18 = 0

		    UnityEngine.Vector2 zero2 = UnityEngine.Vector2.zero

		    rect.anchoredPosition = zero2
		else

		    UnityEngine.RectTransform rect2 = base.Rect
		    System.Single single3 = position.z

		    rect2.set_position()
		    System.Int64 local25 = 4
		    UnityEngine.Vector3[] local26 = new UnityEngine.Vector3[4]

		    UnityEngine.RectTransform rect3 = base.Rect

		    rect3.GetWorldCorners(local26) //(Vector3[] fourCornersArray)
		    System.Single single4 = position.z

		    UnityEngine.RectTransform rect4 = base.Rect

		    UnityEngine.Vector3 position = this.position
		    System.Single single5 = position.z

		    System.Boolean boolean2 = UnityEngine.Vector3.op_Inequality()

		    if (boolean2 != False)

		        UnityEngine.RectTransform rect5 = base.Rect

		        rect5.set_position()
		    endif
            
		    ulong local43 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime
		      = bloodBuffInfo.
		    System.Single local45 = deltaTime * this.BloodQualityAnimationSpeed
		    this._BloodQuality = local45

		    System.Single single6 = System.Math.Min()
		    LocalizedText label_BloodPool = this.Label_BloodPool
		    System.Single local51 =  / 10
		    this._BloodQuality = single6
		      = bloodBuffInfo.

		    System.String string = .ToString("N1") //(String format)

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		    label_BloodPool.SetKeyValue()
		    LocalizedText label_BloodQuality = this.Label_BloodQuality

		    System.String string2 = .ToString("N0") //(String format)

		    StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		    System.Type _ValueType = localizedKeyValue2._ValueType

		    label_BloodQuality.SetKeyValue()
		      = bloodBuffInfo.
		    LocalizedText label_BloodType = this.Label_BloodType

		    StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		    System.Type _ValueType2 = localizedKeyValue3._ValueType

		    label_BloodType.SetKeyValue()
		    UnityEngine.UI.Image image_BloodType = this.Image_BloodType
		      = bloodBuffInfo.

		    image_BloodType.set_sprite()
		    UnityEngine.UI.Image image_BloodQualitySlider = this.Image_BloodQualitySlider
		    System.Single _BloodQuality = this._BloodQuality

		    image_BloodQualitySlider.fillAmount = _BloodQuality
		    System.Collections.Generic.List`1<LocalizedText> tierList = this.TierList
		    ulong local84 = 0
		    ulong local85 = 0
		    System.Int64 local86 = 32
		    ulong local87 = 0

		    while (local84 < )
		        ulong local88 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = tierList._items

		        UnityEngine.GameObject gameObject2 = tierList.gameObject
		        ulong local93 = 0

		        StunShared.UI.UIHelper.SetActive(gameObject2, local93) //(GameObject gameObject, Boolean isActive)

		        UnityEngine.GameObject gameObject3 = gameObject2.gameObject
		        System.Int64 local96 = 1

		        StunShared.UI.UIHelper.SetActive(gameObject3, local96) //(GameObject gameObject, Boolean isActive)
		        ulong local97 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        UnityEngine.RectTransform rect6 = tierList.Rect

		        rect6.set_anchoredPosition()
		        System.Single _BloodQuality2 = this._BloodQuality
		        ulong local104 = 0

		        UnityEngine.Color yellow = UnityEngine.Color.yellow

		        [instruction error - managed method being called is null]

		        tierList.SetColor(local104) //(Color color)
		        System.Collections.Generic.List`1<LocalizedText> tierList2 = this.TierList
		        local85 += 1
		        local86 += 8
		        local87 += 36
		        local84 = local85
		    endwhile
            
		    ulong local108 = 0
		    ulong local109 = 0
		    System.Int32 32 = 32
		    System.Collections.Generic.List`1<ProjectM.UI.BloodTypeBonus> bloodTypeBonusList = this.BloodTypeBonusList
		    ulong local111 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = bloodTypeBonusList._items
		     local113 = _items2[]

		    UnityEngine.GameObject gameObject4 = local113.gameObject
		    ulong local117 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject4, local117) //(GameObject gameObject, Boolean isActive)
		    ulong local118 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    UnityEngine.GameObject gameObject5 = local113.gameObject
		    System.Int64 local122 = 1

		    StunShared.UI.UIHelper.SetActive(gameObject5, local122) //(GameObject gameObject, Boolean isActive)
		      = .
		    ulong local123 = 0

		    UnityEngine.GameObject gameObject6 = gameObject5.gameObject
		    System.Single[] bloodBuffsThresholds = this.BloodBuffsThresholds
		    System.Single single7 = bloodBuffsThresholds[local108]

		    StunShared.UI.UIHelper.SetActive(gameObject6, local123) //(GameObject gameObject, Boolean isActive)
		      = .

		    System.String tierText = this.GetTierText(local108) //(Int32 tier)

		    StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()

		    local86.SetKeyValue()
		    System.Single[] bloodBuffsThresholds2 = this.BloodBuffsThresholds
		      = .
		    System.Single _BloodQuality3 = this._BloodQuality
		    ulong local138 = 0

		    UnityEngine.Color yellow2 = UnityEngine.Color.yellow

		    [instruction error - managed method being called is null]

		    local86.SetColor(local138) //(Color color)
		    System.Single[] bloodBuffsThresholds3 = this.BloodBuffsThresholds
		    System.Single single8 = bloodBuffsThresholds3[local108]

		    if (local108 == bloodBuffsThresholds3.Length)
                goto INSN_18073710F
            endif

		    if (local108 >= 3)
                goto INSN_18073710F
            endif
		      = .

		    UnityEngine.GameObject gameObject7 = local86.gameObject
		    System.Int64 local146 = 1

		    StunShared.UI.UIHelper.SetActive(gameObject7, local146) //(GameObject gameObject, Boolean isActive)
		    System.Single[] bloodBuffsThresholds4 = this.BloodBuffsThresholds
		      = .
		    System.Single _BloodQuality4 = this._BloodQuality

		    gameObject7.fillAmount = _BloodQuality4

		    INSN_18073710F:
		      = .

		    UnityEngine.GameObject gameObject8 = gameObject7.gameObject
		    ulong local153 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject8, local153) //(GameObject gameObject, Boolean isActive)
		      = .

		    StunLocalization.LocalizedString localizedString = gameObject8.Build()

		    local113.Set(local153) //(LocalizedString localizedString)
		    local86 += 8
		    local108 += 1
		    local109 += 36

		    UnityEngine.RectTransform rect7 = base.Rect

		    UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(rect7) //(RectTransform layoutRoot)
		    System.Int64 local162 = 1
		    return local162
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodPoolTooltip
	System.String GetTierText(System.Int32 tier)

		if (tier != 0)

		    if (tier != 1)

		        if (tier != 2)
		            string local2 = tier != 3 ? "V" : "IV"
		            return local2
		        endif
                
		        return "III"
		    endif
            
		    return "II"
		endif
        
		return "I"



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodPoolTooltip
	System.Void SetTooltipPosition(UnityEngine.Vector3 position)

		UnityEngine.RectTransform rect = base.Rect
		System.Single single = position.z

		rect.set_position()
		UnityEngine.Vector3[] local6 = new UnityEngine.Vector3[4]

		UnityEngine.RectTransform rect2 = base.Rect

		rect2.GetWorldCorners(local6) //(Vector3[] fourCornersArray)
		System.Single single2 = position.z

		UnityEngine.RectTransform rect3 = base.Rect

		UnityEngine.Vector3 position = .position
		System.Single single3 = position.z

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		if (boolean != False)

		    UnityEngine.RectTransform rect4 = base.Rect

		    rect4.set_position()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodPoolTooltip
	System.Void DisableTooltip()

		UnityEngine.GameObject gameObject = base.gameObject
		ulong local4 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local4) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodPoolTooltip
	System.Void .ctor()
		System.Single[] local1 = new System.Single[5]

		local1 = new System.Single[] {0, 1106247680, 1114636288, 1119092736, 1120403456}
		this.BloodBuffsThresholds = local1

		base..ctor()
		return


