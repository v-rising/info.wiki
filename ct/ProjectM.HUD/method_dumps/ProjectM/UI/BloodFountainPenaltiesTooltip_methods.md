Type: BloodFountainPenaltiesTooltip


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodFountainPenaltiesTooltip
	System.Void InitializeTooltip(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.AdditionalTooltipSetting additionalTooltipSetting)
		this._EntityManager = entityManager
		this._GameDataSystem = gameDataSystem
		this._PrefabCollectionSystem = prefabCollectionSystem

		UnityEngine.GameObject gameObject = base.gameObject

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Transform parent = transform.parent
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local12) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Transform parent2 = transform.parent
		endif
        

		UnityEngine.RectTransform component = transform.GetComponent<UnityEngine.RectTransform>()
		this._CanvasRect = component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodFountainPenaltiesTooltip
	System.Void SetPrivateData(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem)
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
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodFountainPenaltiesTooltip
	System.Void SetAnchor(ProjectM.UI.AnchorPreset anchorPreset)
		System.Int32 local2 = anchorPreset.value__

		UnityEngine.RectTransform rect = base.Rect

		ProjectM.UI.RectTransformExtensions.SetAnchor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodFountainPenaltiesTooltip
	System.Void SetPivot(ProjectM.UI.PivotPresets pivotPresets)
		System.Int32 local2 = pivotPresets.value__

		UnityEngine.RectTransform rect = base.Rect

		ProjectM.UI.RectTransformExtensions.SetPivot()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodFountainPenaltiesTooltip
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

	Declaring Type: ProjectM.UI.BloodFountainPenaltiesTooltip
	System.Boolean SetTooltip(UnityEngine.Vector3 position, System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data> floorPenalties, System.Int32 floorIndex, System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data> fountainPenalties, System.Int32 fountainIndex)
		System.Single single = position.z

		this.SetData()
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodFountainPenaltiesTooltip
	System.Void SetData(UnityEngine.Vector3 position, System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data> floorPenalties, System.Int32 floorIndex, System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data> fountainPenalties, System.Int32 fountainIndex)

		UnityEngine.GameObject gameObject = base.gameObject
		System.Int64 local10 = 1

		StunShared.UI.UIHelper.SetActive(gameObject, local10) //(GameObject gameObject, Boolean isActive)
		System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry> floorPenaltyList = this.FloorPenaltyList
		ulong local12 = 0
		System.Int64 local13 = 32

		while (local12 < )
		    ulong local14 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = floorPenaltyList._items
		     local16 = _items[local13]

		    if (floorPenalties != 0)

		        if ( > local12)

		            UnityEngine.GameObject gameObject2 = local16.gameObject
		            System.Int64 local20 = 1

		            StunShared.UI.UIHelper.SetActive(gameObject2, local20) //(GameObject gameObject, Boolean isActive)
		            ulong local21 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = .

		            System.String string = local21.ToString()

		            System.String string2 = System.String.Concat("+", string, "%") //(String str0, String str1, String str2)

		            floorPenaltyList.ForceSet(string2) //(String text)
		            System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry> floorPenaltyList2 = this.FloorPenaltyList
		            System.Int32 _size = floorPenaltyList2._size
		              = .

		            System.String string3 = floorPenaltyList.ToString()
		            System.Int32 local32 = _size - 1

		            if (local12 != local32)

		                System.String string4 = floorPenaltyList.ToString()

		                System.String string5 = System.String.Concat(string3, "-", string4) //(String str0, String str1, String str2)
		            else

		                System.String string6 = System.String.Concat(string3, "+") //(String str0, String str1)
		            endif
                    

		            local12.ForceSet(string6) //(String text)
		              = .

		            local12.Set()
		              = .

		            if ( == local12)
                        goto INSN_181CB655D
                    endif

		            local12.SetColor()
		              = .

		            local12.SetColor()

		            INSN_181CB655D:

		            local12.SetColor()
		              = .

		            local12.SetColor()
		        else

		            UnityEngine.GameObject gameObject3 = local16.gameObject
		            ulong local53 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject3, local53) //(GameObject gameObject, Boolean isActive)
		        endif
                
		        local12 += 1
		        System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry> floorPenaltyList3 = this.FloorPenaltyList
		        local12 += 12
		    endwhile
            
		    System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry> fountainPenaltyList = this.FountainPenaltyList
		    System.Int64 local56 = 32

		    if (local12 < )
		        ulong local57 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = fountainPenaltyList._items
		         local59 = _items2[local56]

		        if (floorPenalties != 0)

		            if ( > local12)

		                UnityEngine.GameObject gameObject4 = local59.gameObject
		                System.Int64 local63 = 1

		                StunShared.UI.UIHelper.SetActive(gameObject4, local63) //(GameObject gameObject, Boolean isActive)
		                ulong local64 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                  = .

		                System.String string7 = local64.ToString()

		                System.String string8 = System.String.Concat("+", string7, "%") //(String str0, String str1, String str2)

		                fountainPenaltyList.ForceSet(string8) //(String text)
		                System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry> fountainPenaltyList2 = this.FountainPenaltyList
		                System.Int32 _size2 = fountainPenaltyList2._size
		                  = .

		                if (local12 != _size2)

		                    if ( != _size2)

		                        System.String string9 = fountainPenaltyList.ToString()

		                        System.String string10 = fountainPenaltyList.ToString()

		                        System.String string11 = System.String.Concat(string9, "-", string10) //(String str0, String str1, String str2)
		                    else

		                        System.String string12 = fountainPenaltyList.ToString()
		                    else

		                        System.String string13 = fountainPenaltyList.ToString()

		                        System.String string14 = System.String.Concat(string13, "+") //(String str0, String str1)
		                    endif
                            
		                endif
                        

		                local12.ForceSet(string14) //(String text)
		                  = .

		                local12.Set()
		                  = .

		                if ( == local12)
                            goto INSN_181CB67EE
                        endif

		                local12.SetColor()
		                  = .

		                local12.SetColor()

		                INSN_181CB67EE:

		                local12.SetColor()
		                  = .
		            endif
                    

		            UnityEngine.GameObject gameObject5 = local59.gameObject
		            ulong local95 = 0
		            ulong local96 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject5, local96) //(GameObject gameObject, Boolean isActive)
		            local12 += 1
		            System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry> fountainPenaltyList3 = this.FountainPenaltyList
		            local95 += 8
		            local12 += 12

		            if (fountainPenaltyList3 == 0)
		            endwhile
                    
		            goto INSN_181CB686C
                    
		        else

		            UnityEngine.RectTransform rect = base.Rect

		            UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(rect) //(RectTransform layoutRoot)
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodFountainPenaltiesTooltip
	System.Void SetTooltipPosition(UnityEngine.Vector3 position)
		ulong local2 = 0

		UnityEngine.RectTransform rect = base.Rect

		rect.position = local2
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0
		UnityEngine.Vector3[] local9 = new UnityEngine.Vector3[4]

		UnityEngine.RectTransform rect2 = base.Rect

		rect2.GetWorldCorners(local9) //(Vector3[] fourCornersArray)
		ulong local13 = 0
		System.Int32 0 = 0
		UnityEngine.Vector3 vector3 = local9[]

		if (local6 > vector3)

		    if ( > local7)
		        UnityEngine.Vector3 vector32 = local9[]
		    endif
            
		    UnityEngine.RectTransform _CanvasRect = this._CanvasRect
		    UnityEngine.Vector3 vector33 = local9[]

		    UnityEngine.Vector2 sizeDelta = _CanvasRect.sizeDelta
		    UnityEngine.RectTransform _CanvasRect2 = this._CanvasRect

		    UnityEngine.Vector2 sizeDelta2 = _CanvasRect2.sizeDelta

		    if (local7 <= )
                goto INSN_181CB6B24
            endif
		    UnityEngine.RectTransform _CanvasRect3 = this._CanvasRect

		    UnityEngine.Vector2 sizeDelta3 = _CanvasRect3.sizeDelta

		    INSN_181CB6B24:
		    System.Int32 0 = 0

		    if (local6 <= vector33)
                goto INSN_181CB6BA3
            endif

		    if ( <= local8)
                goto INSN_181CB6BA3
            endif

		    INSN_181CB6BA3:
		    UnityEngine.RectTransform _CanvasRect4 = this._CanvasRect

		    UnityEngine.Vector2 sizeDelta4 = _CanvasRect4.sizeDelta
		    UnityEngine.RectTransform _CanvasRect5 = this._CanvasRect

		    UnityEngine.Vector2 sizeDelta5 = _CanvasRect5.sizeDelta

		    if (local8 <= )
                goto INSN_181CB6C36
            endif
		    UnityEngine.RectTransform _CanvasRect6 = this._CanvasRect

		    UnityEngine.Vector2 sizeDelta6 = _CanvasRect6.sizeDelta

		    INSN_181CB6C36:
		    local13 += 1
		endwhile
        
		goto INSN_181CB6D2F
        

		UnityEngine.RectTransform rect3 = base.Rect

		UnityEngine.Vector3 position = this.position

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		if (boolean == False)
            goto INSN_181CB6CE0
        endif
		ulong local43 = 0

		UnityEngine.RectTransform rect4 = base.Rect

		rect4.position = local43

		INSN_181CB6CE0:
		return

		INSN_181CB6D2F:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodFountainPenaltiesTooltip
	System.Void DisableTooltip()

		UnityEngine.GameObject gameObject = base.gameObject
		ulong local4 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local4) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodFountainPenaltiesTooltip
	System.Void .ctor()

		base..ctor()
		return


