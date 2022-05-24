Type: Message


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject/Message
	System.Void Send(UnityEngine.Transform t)
		UnityEngine.GameObject recipient = this.recipient
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(recipient, local4) //(Object x, Object y)

		if (boolean == False)
		    System.String function = this.function
		    System.String empty = System.String.Empty

		    System.Boolean boolean2 = System.String.Equals(function, empty) //(String a, String b)

		    if (boolean2 == False)
		        System.String function2 = this.function

		        System.Boolean boolean3 = System.String.Equals(function2, "") //(String a, String b)

		        if (boolean3 == False)
		            UnityEngine.GameObject recipient2 = this.recipient
		            System.String function3 = this.function
		            ulong local15 = 0

		            recipient2.SendMessage(function3, t, local15) //(String methodName, Object value, SendMessageOptions options)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject/Message
	System.Void .ctor()

		base..ctor()
		return


