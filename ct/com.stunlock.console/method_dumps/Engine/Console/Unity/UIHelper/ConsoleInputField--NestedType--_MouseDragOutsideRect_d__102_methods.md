Type: <MouseDragOutsideRect>d__102


	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102
	System.Boolean MoveNext()
		Engine.Console.Unity.UIHelper.ConsoleInputField <>4__this = this.<>4__this
		ulong local2 = 0

		if (this.<>1__state <= 1)
		    this.<>1__state = 4294967295

		    if (<>4__this.m_UpdateDrag == local2)
                goto INSN_1856D2F92
            endif

		    if (<>4__this.m_DragPositionOutOfBounds == local2)
                goto INSN_1856D2F92
            endif
		    UnityEngine.UI.Text m_TextComponent = <>4__this.m_TextComponent

		    UnityEngine.RectTransform rectTransform = m_TextComponent.rectTransform
		    UnityEngine.EventSystems.PointerEventData eventData = this.eventData
		    UnityEngine.Vector2 position = eventData.<position>k__BackingField
		    System.Single single = eventData.<position>k__BackingField.y

		    UnityEngine.Camera pressEventCamera = eventData.pressEventCamera

		    System.Boolean boolean = UnityEngine.RectTransformUtility.ScreenPointToLocalPointInRectangle()
		    UnityEngine.UI.Text m_TextComponent2 = <>4__this.m_TextComponent

		    UnityEngine.RectTransform rectTransform2 = m_TextComponent2.rectTransform

		    UnityEngine.Rect rect = .rect

		    [instruction error - managed method being called is null]

		    if (constant20 <= local3)

		        System.Single xMax = .xMax

		        if (local3 <= xMax)
                    goto INSN_1856D2F3D
                endif
		        ulong local24 = 0

		        <>4__this.MoveRight(True, local24) //(Boolean shift, Boolean ctrl)
		    else
		        ulong local26 = 0

		        <>4__this.MoveLeft(True, local26) //(Boolean shift, Boolean ctrl)
		    endif
            

		    <>4__this.UpdateLabel()
		    UnityEngine.WaitForSeconds waitForSeconds = new UnityEngine.WaitForSeconds()

		    waitForSeconds..ctor(0.05000000074505806) //(Single seconds)
		    this.<>2__current = waitForSeconds
		    this.<>1__state = 1
		endif
        
		return local2

		INSN_1856D2F92:
		<>4__this.m_DragCoroutine = local2
		ulong local31 = 0
		return local31
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


