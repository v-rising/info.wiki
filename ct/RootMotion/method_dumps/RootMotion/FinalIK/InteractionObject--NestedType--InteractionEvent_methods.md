Type: InteractionEvent


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject/InteractionEvent
	System.Void Activate(UnityEngine.Transform t)
		UnityEngine.Events.UnityEvent unityEvent = this.unityEvent

		unityEvent.Invoke()
		RootMotion.FinalIK.InteractionObject/AnimatorEvent[] animations = this.animations
		ulong local5 = 0
		System.Int32 length = animations.Length

		if (local5 < length)
		    RootMotion.FinalIK.InteractionObject/AnimatorEvent animatorEvent = animations[local5]
		    System.Boolean pickUp = this.pickUp

		    animatorEvent.Activate(pickUp) //(Boolean pickUp)
		    local5 += 1
		endif
        
		RootMotion.FinalIK.InteractionObject/Message[] messages = this.messages
		System.Int32 length2 = messages.Length

		if (local5 >= length2)
            goto INSN_185E5B6D9
        endif
		RootMotion.FinalIK.InteractionObject/Message message = messages[local5]
		UnityEngine.GameObject recipient = message.recipient
		ulong local15 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(recipient, local15) //(Object x, Object y)

		if (boolean != False)
            goto INSN_185E5B6D0
        endif
		System.String function = message.function
		System.String empty = System.String.Empty

		System.Boolean boolean2 = System.String.Equals(function, empty) //(String a, String b)

		if (boolean2 != False)
            goto INSN_185E5B6D0
        endif
		System.String function2 = message.function

		System.Boolean boolean3 = System.String.Equals(function2, "") //(String a, String b)

		if (boolean3 != False)
            goto INSN_185E5B6D0
        endif
		UnityEngine.GameObject recipient2 = message.recipient
		System.String function3 = message.function
		ulong local26 = 0

		recipient2.SendMessage(function3, t, local26) //(String methodName, Object value, SendMessageOptions options)

		INSN_185E5B6D0:
		local5 += 1

		INSN_185E5B6D9:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject/InteractionEvent
	System.Void .ctor()

		base.Initialize()
		return


