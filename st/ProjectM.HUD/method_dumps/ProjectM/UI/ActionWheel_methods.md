Type: ActionWheel


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheel
	ProjectM.UI.ActionWheelPart get_SelectedPart()
		ProjectM.UI.ActionWheelPart SelectedPart = this.<SelectedPart>k__BackingField
		return SelectedPart



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheel
	System.Void set_SelectedPart(ProjectM.UI.ActionWheelPart value)
		this.<SelectedPart>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheel
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		System.Collections.Generic.List`1<ProjectM.UI.ActionWheelPart> list = new System.Collections.Generic.List`1<ProjectM.UI.ActionWheelPart>()

		list..ctor()
		this._ActionWheelPartList = list
		System.Collections.Generic.List`1<ProjectM.UI.ActionWheelPartImage> list2 = new System.Collections.Generic.List`1<ProjectM.UI.ActionWheelPartImage>()

		list2..ctor()
		this._ActionWheelPartIconList = list2
		UnityEngine.GameObject parent = this.Parent
		ulong local5 = 0

		StunShared.UI.UIHelper.SetActive(parent, local5) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheel
	System.Void GenerateWheel(System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData> actionList)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.UI.ActionWheelPart> _ActionWheelPartList = this._ActionWheelPartList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    UnityEngine.GameObject gameObject = local2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		local3 += 1

		.Dispose()

		if (constant36 != 0)
            goto INSN_180D82527
        endif

		if (local3 == 0)
            goto INSN_180D81FD9
        endif
		System.Int32 -1 = 4294967295

		INSN_180D81FD9:

		.Clear()

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_180D82087
        endif

		UnityEngine.GameObject gameObject2 = local2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_180D82087:
		ulong local20 = 0

		.Dispose()

		if (constant60 != 0)
            goto INSN_180D82538
        endif

		.Clear()

		if (local20 >= -1)
            goto INSN_180D824A2
        endif
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		ProjectM.UI.ActionWheelPart actionWheelPart = UnityEngine.Object.Instantiate<ProjectM.UI.ActionWheelPart>()
		UnityEngine.UI.Image part = actionWheelPart.Part
		  =  * .

		part.fillAmount = 1

		UnityEngine.RectTransform component = actionWheelPart.GetComponent<UnityEngine.RectTransform>()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z

		component.Rotate()
		actionWheelPart.<PrefabGUID>k__BackingField = 0
		actionWheelPart.Type = 0
		actionWheelPart.<Unlocked>k__BackingField = 0
		actionWheelPart.<Text>k__BackingField = 0

		component.Add(actionWheelPart) //(T item)

		ProjectM.UI.ActionWheelPartImage actionWheelPartImage = UnityEngine.Object.Instantiate<ProjectM.UI.ActionWheelPartImage>()
		UnityEngine.UI.Image icon = actionWheelPartImage.Icon

		icon.set_sprite()
		UnityEngine.UI.Image icon2 = actionWheelPartImage.Icon
		ulong local35 = 0

		if ( == local35)
            goto INSN_180D8233A
        endif

		UnityEngine.Color white = UnityEngine.Color.white

		INSN_180D8233A:

		UnityEngine.Color black = UnityEngine.Color.black

		icon2.set_color()
		LocalizedText name = actionWheelPartImage.Name
		name.LocalizationKey = 0

		UnityEngine.Transform transform = actionWheelPartImage.transform
		ulong local42 = 0

		UnityEngine.Vector2 up = UnityEngine.Vector2.up

		UnityEngine.Vector3 vector3 = StunShared.UI.UIHelper.RotateVector()
		System.Single single2 = vector3.z

		transform.set_localPosition()

		UnityEngine.GameObject gameObject3 = actionWheelPartImage.gameObject

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		StunShared.UI.UIHelper.SetActive(gameObject3, boolean3) //(GameObject gameObject, Boolean isActive)

		gameObject3.Add(actionWheelPartImage) //(T item)
		local20 += 1
		local20 += 40

		INSN_180D824A2:

		UnityEngine.Transform transform2 = gameObject3.transform

		transform2.SetAsLastSibling()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180D82527:
		throw new System.NullReferenceException()

		INSN_180D82538:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheel
	System.Single FindDegree(UnityEngine.Vector2 vector)
		ulong local3 = 0

		if (local3 > vector)
		endif
        
		return vector



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheel
	System.Void UpdateWheel(System.Boolean isGamepad)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		UnityEngine.GameObject gameObject = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		System.Collections.Generic.List`1<ProjectM.UI.ActionWheelPart> _ActionWheelPartList = this._ActionWheelPartList
		System.Int32 _size = _ActionWheelPartList._size

		if (_size != 0)
		    System.Single local9 =  * 0.5

		    if (isGamepad == False)

		        UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		        System.Single single = mousePosition.z

		        UnityEngine.RectTransform rect = base.Rect

		        UnityEngine.Vector3 position = .position
		        System.Single single2 = position.z

		        UnityEngine.Vector3 mousePosition2 = UnityEngine.Input.mousePosition
		        System.Single single3 = mousePosition2.z

		        UnityEngine.RectTransform rect2 = base.Rect

		        UnityEngine.Vector3 position2 = .position
		        System.Single single4 = position2.z

		        UnityEngine.Vector2 normalized = .normalized
		        ulong local31 = 0

		        if (local31 > )
		        endif
                

		        System.Single magnitude = .magnitude
		        UnityEngine.UI.Image center = this.Center

		        UnityEngine.RectTransform rectTransform = center.rectTransform

		        UnityEngine.Vector2 sizeDelta = rectTransform.sizeDelta
		        System.Single local39 = sizeDelta * 0.5
		    else

		        System.Single axis = UnityEngine.Input.GetAxis("LeftStickHorizontal") //(String axisName)

		        System.Single axis2 = UnityEngine.Input.GetAxis("LeftStickVertical") //(String axisName)

		        System.Single magnitude2 = .magnitude

		        .Normalize()
		        ulong local46 = 0
		        ulong local47 = 0

		        if (local47 > axis)
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.UI.ActionWheelPart> _ActionWheelPartList2 = this._ActionWheelPartList
		        ulong local49 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _ActionWheelPartList2._items
		        T t = _items[]
		        this.<SelectedPart>k__BackingField = t
		        System.Collections.Generic.List`1<ProjectM.UI.ActionWheelPart> _ActionWheelPartList3 = this._ActionWheelPartList

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean == False)
                    goto INSN_180D82D0A
                endif
		        ProjectM.UI.ActionWheelPart SelectedPart = this.<SelectedPart>k__BackingField

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(local3, SelectedPart) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_180D82B89
                endif

		        if ( != 0)
                    goto INSN_180D82B89
                endif
		          = local3.

		        [instruction error - managed method being called is null]
		        UnityEngine.Color selectPartColor = this.SelectPartColor
		        //UNKNOWN CLASS OFFSET READ HERE

		        System.Boolean boolean3 = UnityEngine.Color.op_Inequality(local46, selectPartColor) //(Color lhs, Color rhs)

		        if (boolean3 == False)
                    goto INSN_180D82AC0
                endif
		          = local3.

		        INSN_180D82B89:

		        if ( != 0)
                    goto INSN_180D82C70
                endif
		          = local3.

		        System.Boolean boolean4 = ProjectM.PrefabGUID.op_Equality(local46, local2) //(PrefabGUID guid1, PrefabGUID guid2)
		          = local3.

		        if (boolean4 != False)
                    goto INSN_180D82C11
                endif

		        System.Object object = .System.IConvertible.ToType()
		        UnityEngine.Color lockedPartColor = this.LockedPartColor

		        System.Boolean boolean5 = UnityEngine.Color.op_Inequality()

		        if (boolean5 == False)
                    goto INSN_180D82CE7
                endif
		          = local3.

		        INSN_180D82C11:
		          = boolean5.
		        UnityEngine.Color disabledPartColor = this.DisabledPartColor

		        System.Boolean boolean6 = UnityEngine.Color.op_Inequality()

		        if (boolean6 == False)
                    goto INSN_180D82CE7
                endif
		          = local3.

		        INSN_180D82C70:
		          = local3.
		          = boolean6.
		        UnityEngine.Color unlockedPartColor = this.UnlockedPartColor

		        System.Boolean boolean7 = UnityEngine.Color.op_Inequality()

		        if (boolean7 == False)
                    goto INSN_180D82CE7
                endif
		          = local3.
		        UnityEngine.Color unlockedPartColor2 = this.UnlockedPartColor
		          = boolean7.

		        INSN_180D82CE7:

		        if ( == 0)
                    goto INSN_180D82AC0
                endif
		        this.<SelectedPart>k__BackingField = local2

		        INSN_180D82D0A:

		        .Dispose()

		        if (local82 != 0)
                    goto INSN_180D83029
                endif

		        UnityEngine.GameObject gameObject2 = .gameObject

		        if (constant95 != 0)
                    goto INSN_180D82DC4
                endif
		        ulong local86 = 0

		        System.Boolean boolean8 = UnityEngine.Object.op_Inequality(local3, local86) //(Object x, Object y)

		        if (boolean8 == False)
                    goto INSN_180D82DC4
                endif
		          = boolean8.
		        ulong local88 = 0

		        System.Int64 workingSet = System.Environment.WorkingSet

		        [instruction error - managed method being called is null]

		        INSN_180D82DC4:
		        ulong local91 = 0

		        StunShared.UI.UIHelper.SetActive(gameObject2, local91) //(GameObject gameObject, Boolean isActive)

		        UnityEngine.GameObject gameObject3 = gameObject2.gameObject

		        if (constant95 != 0)
                    goto INSN_180D82E51
                endif
		        ulong local96 = 0

		        System.Boolean boolean9 = UnityEngine.Object.op_Equality(local3, local96) //(Object x, Object y)

		        if (boolean9 != False)
                    goto INSN_180D82E51
                endif
		          = boolean9.
		        ulong local98 = 0

		        System.Int64 workingSet2 = System.Environment.WorkingSet

		        [instruction error - managed method being called is null]

		        INSN_180D82E51:

		        StunShared.UI.UIHelper.SetActive(gameObject3, True) //(GameObject gameObject, Boolean isActive)

		        if (constant95 == 0)
                    goto INSN_180D82ED2
                endif

		        UnityEngine.Color yellow = UnityEngine.Color.yellow

		        System.Int32 int32 = local3.CompareTo()
		    endif
            
		    return

		    INSN_180D82ED2:

		    UnityEngine.Color white = UnityEngine.Color.white

		    System.Boolean boolean10 = isGamepad.Equals()
		    ProjectM.UI.ActionWheelPart SelectedPart2 = this.<SelectedPart>k__BackingField
		    ProjectM.PrefabGUID PrefabGUID = SelectedPart2.<PrefabGUID>k__BackingField
		    ulong local111 = 0

		    [instruction error - managed method being called is null]
		    System.Int32 local113 = PrefabGUID.GuidHash

		    [instruction error - managed method being called is null]

		    if (SelectedPart2 == 0)
                goto INSN_180D82EA6
            endif
		    LocalizedText name = this.Name
		    ProjectM.UI.ActionWheelPart SelectedPart3 = this.<SelectedPart>k__BackingField
		    ulong local116 = 0

		    if (SelectedPart3.<Unlocked>k__BackingField == local116)
                goto INSN_180D82F5C
            endif

		    UnityEngine.Color white2 = UnityEngine.Color.white

		    INSN_180D82F5C:

		    [instruction error - managed method being called is null]

		    name.SetColor()
		    LocalizedText name2 = this.Name
		    ProjectM.UI.ActionWheelPart SelectedPart4 = this.<SelectedPart>k__BackingField

		    if (SelectedPart4.<Unlocked>k__BackingField == False)
                goto INSN_180D82FAF
            endif

		    INSN_180D82FAF:
		    StunLocalization.LocalizationKey lKey_Undiscovered = this.LKey_Undiscovered

		    name2.Set(lKey_Undiscovered) //(LocalizationKey localizationKey)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheel
	System.Boolean IsVisible()
		UnityEngine.GameObject parent = this.Parent

		System.Boolean activeSelf = parent.activeSelf
		return activeSelf
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheel
	System.Void .ctor()
		this.CachPartCount = 4
		this.PartDistanceFromCenter = 175
		this.WheelSpaceBetweenParts = 0.02

		base..ctor()
		return


