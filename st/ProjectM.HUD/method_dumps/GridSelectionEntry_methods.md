Type: GridSelectionEntry


	Generated Pseudocode:

	Declaring Type: GridSelectionEntry
	System.Void OnBeginDrag(UnityEngine.EventSystems.PointerEventData eventData)

		if (eventData.<button>k__BackingField == 0)
		    System.Action`1<UnityEngine.EventSystems.PointerEventData> onBeginDragAction = this.OnBeginDragAction

		    if (onBeginDragAction != 0)

		        onBeginDragAction.Invoke(eventData) //(T obj)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GridSelectionEntry
	System.Void OnDrag(UnityEngine.EventSystems.PointerEventData eventData)

		if (eventData.<button>k__BackingField == 0)
		    System.Action`1<UnityEngine.EventSystems.PointerEventData> onDragAction = this.OnDragAction

		    if (onDragAction != 0)

		        onDragAction.Invoke(eventData) //(T obj)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GridSelectionEntry
	System.Void OnDrop(UnityEngine.EventSystems.PointerEventData eventData)

		if (eventData.<button>k__BackingField == 0)
		    System.Action onDropAction = this.OnDropAction

		    if (onDropAction != 0)

		        onDropAction.Invoke()
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GridSelectionEntry
	System.Void OnEndDrag(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action onEndDragAction = this.OnEndDragAction

		if (onEndDragAction != 0)

		    onEndDragAction.Invoke()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: GridSelectionEntry
	System.Void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)

		if (this.SelectOnMouseDown == False)
		    UnityEngine.EventSystems.PointerEventData/InputButton button = eventData.<button>k__BackingField

		    if (button == 0)
		        System.Action onLeftClicked = this.OnLeftClicked

		        if (onLeftClicked != 0)

		            onLeftClicked.Invoke()
		        endif
                

		        if (button != 1)
                    goto INSN_18126F076
                endif
		        System.Action onRightClicked = this.OnRightClicked

		        if (onRightClicked == 0)
                    goto INSN_18126F076
                endif

		        onRightClicked.Invoke()
		        UnityEngine.EventSystems.PointerEventData/InputButton button2 = eventData.<button>k__BackingField

		        INSN_18126F076:

		        if (button2 != 2)
                    goto INSN_18126F08B
                endif
		        System.Action onMiddleClicked = this.OnMiddleClicked

		        if (onMiddleClicked == 0)
                    goto INSN_18126F08B
                endif

		        onMiddleClicked.Invoke()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GridSelectionEntry
	System.Void OnPointerDown(UnityEngine.EventSystems.PointerEventData eventData)

		if (this.SelectOnMouseDown != False)
		    UnityEngine.EventSystems.PointerEventData/InputButton button = eventData.<button>k__BackingField

		    if (button == 0)
		        System.Action onLeftClicked = this.OnLeftClicked

		        if (onLeftClicked != 0)

		            onLeftClicked.Invoke()
		        endif
                

		        if (button != 1)
                    goto INSN_18126F0F6
                endif
		        System.Action onRightClicked = this.OnRightClicked

		        if (onRightClicked == 0)
                    goto INSN_18126F0F6
                endif

		        onRightClicked.Invoke()
		        UnityEngine.EventSystems.PointerEventData/InputButton button2 = eventData.<button>k__BackingField

		        INSN_18126F0F6:

		        if (button2 != 2)
                    goto INSN_18126F10B
                endif
		        System.Action onMiddleClicked = this.OnMiddleClicked

		        if (onMiddleClicked == 0)
                    goto INSN_18126F10B
                endif

		        onMiddleClicked.Invoke()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GridSelectionEntry
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		this.IsHovered = True
		return



	Generated Pseudocode:

	Declaring Type: GridSelectionEntry
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		this.IsHovered = False
		return



	Generated Pseudocode:

	Declaring Type: GridSelectionEntry
	System.Void OnDisable()
		this.IsHovered = False
		return



	Generated Pseudocode:

	Declaring Type: GridSelectionEntry
	System.Void .ctor()

		base..ctor()
		return


