Type: <CaretBlink>d__85


	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85
	System.Boolean MoveNext()
		Engine.Console.Unity.UIHelper.ConsoleInputField <>4__this = this.<>4__this
		System.Int32 <>1__state = this.<>1__state

		if (<>1__state != 0)

		    if (<>1__state != 0)

		        if (<>1__state == 1)
		        endif
                
		        this.<>1__state = 4294967295

		        if (<>4__this.m_AllowInput != False)
		            System.Single m_CaretBlinkRate = <>4__this.m_CaretBlinkRate
		            ulong local4 = 0

		            if (m_CaretBlinkRate > local4)
		                ulong local5 = 0

		                System.Single unscaledTime = UnityEngine.Time.unscaledTime
		                System.Single local7 =  * 0.5

		                if (<>4__this.m_CaretVisible != )
		                    <>4__this.m_CaretVisible = 

		                    <>4__this.UpdateGeometry()
		                endif
                        
		                System.Int64 local10 = 1
		                this.<>1__state = 2
		                return local10
		            endif
                    
		        endif
                
		        ulong local12 = 0
		        return local12
		    endif
            
		    this.<>1__state = 4294967295
		    <>4__this.m_CaretVisible = True
		    System.Int64 local14 = 1
		    this.<>1__state = 1
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


