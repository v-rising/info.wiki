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
                    goto INSN_182B8FB36
                endif
		        System.Action onRightClicked = this.OnRightClicked

		        if (onRightClicked == 0)
                    goto INSN_182B8FB36
                endif

		        onRightClicked.Invoke()
		        UnityEngine.EventSystems.PointerEventData/InputButton button2 = eventData.<button>k__BackingField

		        INSN_182B8FB36:

		        if (button2 != 2)
                    goto INSN_182B8FB4B
                endif
		        System.Action onMiddleClicked = this.OnMiddleClicked

		        if (onMiddleClicked == 0)
                    goto INSN_182B8FB4B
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
                    goto INSN_182B8FBB6
                endif
		        System.Action onRightClicked = this.OnRightClicked

		        if (onRightClicked == 0)
                    goto INSN_182B8FBB6
                endif

		        onRightClicked.Invoke()
		        UnityEngine.EventSystems.PointerEventData/InputButton button2 = eventData.<button>k__BackingField

		        INSN_182B8FBB6:

		        if (button2 != 2)
                    goto INSN_182B8FBCB
                endif
		        System.Action onMiddleClicked = this.OnMiddleClicked

		        if (onMiddleClicked == 0)
                    goto INSN_182B8FBCB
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


