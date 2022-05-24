Type: StunScrollRect


	Generated Pseudocode:

	Declaring Type: StunScrollRect
	System.Void Initialize(UnityEngine.RectTransform prefab, System.Int32 stepsPerEntry)
		this._StepsPerEntry = stepsPerEntry
		this._Prefab = prefab



	Generated Pseudocode:

	Declaring Type: StunScrollRect
	System.Void Refresh(System.Int32 entriesCount, System.Int32& minIndex, System.Int32& maxIndex)
		UnityEngine.RectTransform viewRect = this.ViewRect

		UnityEngine.Rect rect = this.rect

		[instruction error - managed method being called is null]
		UnityEngine.RectTransform _Prefab = this._Prefab

		UnityEngine.Rect rect2 = this.rect

		[instruction error - managed method being called is null]
		UnityEngine.UI.Scrollbar verticalScrollbar = this.VerticalScrollbar
		 += 1
		entriesCount -= 

		UnityEngine.GameObject gameObject = verticalScrollbar.gameObject
		System.Boolean local16 = entriesCount > 

		StunShared.UI.UIHelper.SetActive(gameObject, local16) //(GameObject gameObject, Boolean isActive)

		if (entriesCount < )
		    UnityEngine.UI.Scrollbar verticalScrollbar2 = this.VerticalScrollbar
		    ulong local20 = 0

		    verticalScrollbar2.value = local20
		endif
        
		UnityEngine.UI.Scrollbar verticalScrollbar3 = this.VerticalScrollbar

		[instruction error - managed method being called is null]

		if (gameObject != 0)
            goto INSN_180FC2E9E
        endif

		INSN_180FC2E9E:

		verticalScrollbar3.size = 1
		UnityEngine.UI.Scrollbar verticalScrollbar4 = this.VerticalScrollbar
		entriesCount += 1

		verticalScrollbar4.numberOfSteps = entriesCount
		UnityEngine.UI.Scrollbar verticalScrollbar5 = this.VerticalScrollbar

		System.Single value = verticalScrollbar5.value
		minIndex.m_value = Math
		 += 
		maxIndex.m_value = Math
		UnityEngine.UI.Scrollbar verticalScrollbar6 = this.VerticalScrollbar
		System.Int32 m_NumberOfSteps = verticalScrollbar6.m_NumberOfSteps

		if (entriesCount <= )
            goto INSN_180FC30A7
        endif
		UnityEngine.RectTransform contentRect = this.ContentRect

		UnityEngine.Vector3 localPosition = .localPosition
		UnityEngine.RectTransform contentRect2 = this.ContentRect

		UnityEngine.Rect rect3 = .rect

		[instruction error - managed method being called is null]
		UnityEngine.RectTransform viewRect2 = this.ViewRect

		UnityEngine.Rect rect4 = .rect

		[instruction error - managed method being called is null]
		UnityEngine.RectTransform contentRect3 = this.ContentRect

		UnityEngine.Vector3 localPosition2 = .localPosition
		System.Single single = localPosition2.z

		contentRect.set_localPosition()
		return

		INSN_180FC30A7:
		UnityEngine.RectTransform contentRect4 = this.ContentRect

		UnityEngine.Vector3 localPosition3 = contentRect.localPosition
		UnityEngine.RectTransform _Prefab2 = this._Prefab

		UnityEngine.Rect rect5 = contentRect.rect

		[instruction error - managed method being called is null]
		UnityEngine.RectTransform contentRect5 = this.ContentRect

		UnityEngine.Vector3 localPosition4 = contentRect.localPosition
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunScrollRect
	System.Void OnScroll(UnityEngine.EventSystems.PointerEventData eventData)
		UnityEngine.UI.Scrollbar verticalScrollbar = this.VerticalScrollbar
		System.Single single = eventData.<scrollDelta>k__BackingField.y

		System.Single value = verticalScrollbar.value

		verticalScrollbar.value = single
		UnityEngine.UI.Scrollbar verticalScrollbar2 = this.VerticalScrollbar

		System.Single value2 = verticalScrollbar2.value
		single = value2

		System.Boolean isNaN = System.Single.IsNaN(value2) //(Single f)

		if (isNaN == False)

		    if (single > 1)
		    endif
            
		endif
        

		System.Boolean isNaN2 = System.Single.IsNaN(single) //(Single f)
		ulong local15 = 0

		if (isNaN2 != False)
            goto INSN_180FC2D50
        endif

		if (local15 <= single)
            goto INSN_180FC2D53
        endif

		INSN_180FC2D50:
		ulong local16 = 0

		INSN_180FC2D53:

		verticalScrollbar2.value = local16
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunScrollRect
	System.Void .ctor()

		base..ctor()
		return


