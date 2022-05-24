Type: CharacterPosition


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger/CharacterPosition
	UnityEngine.Vector3 get_offset3D()
		this. = 
		this. = constant1
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger/CharacterPosition
	UnityEngine.Vector3 get_direction3D()

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single2 = forward.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector3.z
		this. = single3
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger/CharacterPosition
	System.Boolean IsInRange(UnityEngine.Transform character, UnityEngine.Transform trigger, System.Single& error)
		ulong local4 = 0
		error.m_value = local4

		if (this.use != local4)
		    ulong local5 = 0

		    if (local5 < this.radius)

		        if (local5 < this.maxAngle)

		            UnityEngine.Vector3 forward = .forward
		            System.Single single = forward.z

		            if (this.fixYAxis != False)
		            endif
                    

		            UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		            System.Single single2 = zero.z

		            System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		            if (boolean != False)
                        goto INSN_184516952
                    endif

		            if (this.fixYAxis == boolean)
                        goto INSN_18451668E
                    endif

		            UnityEngine.Vector3 up = UnityEngine.Vector3.up

		            INSN_18451668E:

		            UnityEngine.Vector3 up2 = .up
		            System.Single single3 = up2.z

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		            UnityEngine.Vector3 position = .position
		            System.Single single4 = this.offset.y
		            System.Single single5 = position.z

		            UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		            System.Single single6 = vector3.z

		            if (this.orbit == False)
                        goto INSN_1845167A8
                    endif

		            UnityEngine.Vector3 position2 = .position

		            INSN_1845167A8:

		            UnityEngine.Vector3 position3 = .position
		            System.Single single7 = position3.z

		            [instruction error - managed method being called is null]

		            UnityEngine.Vector3 position4 = .position
		            System.Single single8 = position4.z

		            UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Project()

		            System.Single magnitude = .magnitude
		            ulong local46 = 0

		            if (this.orbit != local46)
                        goto INSN_1845169A8
                    endif

		            System.Single magnitude2 = .magnitude

		            if (magnitude2 <= this.radius)
                        goto INSN_1845169DE
                    endif
		        endif
                
		        ulong local48 = 0
		        return local48

		        INSN_1845169A8:

		        System.Single magnitude3 = .magnitude

		        System.Single magnitude4 = .magnitude
		        System.Single radius = this.radius

		        if (magnitude3 > magnitude4)
                    goto INSN_184516952
                endif

		        if (magnitude4 > radius)
                    goto INSN_184516952
                endif

		        INSN_1845169DE:
		        ulong local54 = 0

		        UnityEngine.Vector3 up3 = UnityEngine.Vector3.up
		        magnitude3 = local53
		        System.Single single9 = up3.z

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis(magnitude4, local54) //(Single angle, Vector3 axis)

		        UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward
		        System.Single single10 = forward2.z

		        UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single11 = vector33.z

		        UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single12 = vector34.z

		        [instruction error - managed method being called is null]

		        if (this.orbit == False)
                    goto INSN_184516C55
                endif

		        UnityEngine.Vector3 position5 = .position
		        System.Single single13 = position5.z
		        magnitude4 = magnitude3

		        UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		        System.Single single14 = zero2.z

		        System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		        if (boolean2 == False)
                    goto INSN_184516B47
                endif

		        UnityEngine.Vector3 forward3 = UnityEngine.Vector3.forward
		        System.Single single15 = forward3.z

		        INSN_184516B47:

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.LookRotation()

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Inverse()

		        UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single16 = vector35.z
		        System.Single local88 = local4 * 57.29578
		        single16 = local88

		        UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.AngleAxis()

		        UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single17 = vector36.z

		        INSN_184516C55:

		        UnityEngine.Vector3 forward4 = .forward
		        System.Single single18 = forward4.z

		        System.Single single19 = UnityEngine.Vector3.Angle()
		        System.Single maxAngle = this.maxAngle

		        if (single19 > maxAngle)
                    goto INSN_184516952
                endif
		        System.Single local100 = single19 * 180
		        error.m_value = local100
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger/CharacterPosition
	System.Void .ctor()
		this.maxAngle = 45
		this.radius = 0.5

		base..ctor()
		return


