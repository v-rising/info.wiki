Type: SCTCanvas


	Generated Pseudocode:

	Declaring Type: SCTCanvas
	System.Void Simulate(System.Int32 type)

		if (type == 0)
		    SCTCanvas/<SimulateAOEDamageCoroutine>d__5 enumeratorInstance = new SCTCanvas/<SimulateAOEDamageCoroutine>d__5()
		    ulong local4 = 0

		    enumeratorInstance..ctor(local4) //(Int32 <>1__state)
		else

		    if (type == 1)
		        SCTCanvas/<SimulateSwipeDamageCoroutine>d__6 enumeratorInstance2 = new SCTCanvas/<SimulateSwipeDamageCoroutine>d__6()
		        ulong local7 = 0

		        enumeratorInstance2..ctor(local7) //(Int32 <>1__state)
		    endif
            
		    enumeratorInstance2.<>4__this = this

		    UnityEngine.Coroutine coroutine = base.StartCoroutine(enumeratorInstance2) //(IEnumerator routine)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SCTCanvas
	System.Collections.IEnumerator SimulateAOEDamageCoroutine()
		SCTCanvas/<SimulateAOEDamageCoroutine>d__5 enumeratorInstance = new SCTCanvas/<SimulateAOEDamageCoroutine>d__5()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SCTCanvas
	System.Collections.IEnumerator SimulateSwipeDamageCoroutine()
		SCTCanvas/<SimulateSwipeDamageCoroutine>d__6 enumeratorInstance = new SCTCanvas/<SimulateSwipeDamageCoroutine>d__6()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SCTCanvas
	System.Void .ctor()

		base..ctor()
		return


