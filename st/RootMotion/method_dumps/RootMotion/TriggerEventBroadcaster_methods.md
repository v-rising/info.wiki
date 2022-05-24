Type: TriggerEventBroadcaster


	Generated Pseudocode:

	Declaring Type: RootMotion.TriggerEventBroadcaster
	System.Void OnTriggerEnter(UnityEngine.Collider collider)
		UnityEngine.GameObject target = this.target
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(target, local4) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.GameObject target2 = this.target

		    target2.SendMessage("OnTriggerEnter", collider, 1) //(String methodName, Object value, SendMessageOptions options)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.TriggerEventBroadcaster
	System.Void OnTriggerStay(UnityEngine.Collider collider)
		UnityEngine.GameObject target = this.target
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(target, local4) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.GameObject target2 = this.target

		    target2.SendMessage("OnTriggerStay", collider, 1) //(String methodName, Object value, SendMessageOptions options)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.TriggerEventBroadcaster
	System.Void OnTriggerExit(UnityEngine.Collider collider)
		UnityEngine.GameObject target = this.target
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(target, local4) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.GameObject target2 = this.target

		    target2.SendMessage("OnTriggerExit", collider, 1) //(String methodName, Object value, SendMessageOptions options)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.TriggerEventBroadcaster
	System.Void .ctor()

		base..ctor()
		return


