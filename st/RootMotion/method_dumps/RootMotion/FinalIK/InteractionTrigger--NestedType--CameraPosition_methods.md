Type: CameraPosition


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger/CameraPosition
	UnityEngine.Quaternion GetRotation()

		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 forward = this.forward

		if ("{il2cpp array field il2cppMethodInfo->}" != 0)
		endif
        

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean != False)
            goto INSN_1845160CF
        endif

		if ("{il2cpp array field il2cppMethodInfo->}" == boolean)
            goto INSN_18451605A
        endif

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		INSN_18451605A:

		UnityEngine.Transform transform2 = this.transform

		UnityEngine.Vector3 up2 = this.up
		System.Single single = up2.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		this. = constant9
		return this

		INSN_1845160CF:

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger/CameraPosition
	System.Boolean IsInRange(UnityEngine.Transform raycastFrom, UnityEngine.RaycastHit hit, UnityEngine.Transform trigger, System.Single& error)
		UnityEngine.Collider lookAtTarget = this.lookAtTarget
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lookAtTarget, local7) //(Object x, Object y)

		if (boolean == False)
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(raycastFrom, local10) //(Object x, Object y)

		    if (boolean2 == False)

		        UnityEngine.Collider collider = hit.collider
		        UnityEngine.Collider lookAtTarget2 = this.lookAtTarget

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(collider, lookAtTarget2) //(Object x, Object y)

		        if (boolean3 == False)

		            System.Single distance = hit.distance

		            if (distance <= this.maxDistance)

		                UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		                System.Boolean boolean4 = UnityEngine.Vector3.op_Equality()

		                if (boolean4 == False)
		                    ulong local25 = 0

		                    if (local25 < this.maxDistance)

		                        if (local25 < this.maxAngle)
		                            UnityEngine.Collider lookAtTarget3 = this.lookAtTarget

		                            UnityEngine.Transform transform = lookAtTarget3.transform

		                            UnityEngine.Vector3 forward = lookAtTarget3.forward

		                            if (this.fixYAxis != False)
		                            endif
                                    

		                            UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		                            System.Boolean boolean5 = UnityEngine.Vector3.op_Equality()

		                            if (boolean5 != False)
                                        goto INSN_18451638D
                                    endif

		                            if (this.fixYAxis == boolean5)
                                        goto INSN_184516334
                                    endif

		                            UnityEngine.Vector3 up = UnityEngine.Vector3.up

		                            INSN_184516334:
		                            UnityEngine.Collider lookAtTarget4 = this.lookAtTarget

		                            UnityEngine.Transform transform2 = lookAtTarget4.transform

		                            UnityEngine.Vector3 up2 = lookAtTarget4.up
		                            System.Single single = up2.z

		                            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		                            INSN_18451638D:

		                            UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		                            UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		                            UnityEngine.Vector3 position = single.position
		                            System.Single single2 = position.z

		                            [instruction error - managed method being called is null]
		                              = single2.

		                            System.Single single3 = UnityEngine.Vector3.Angle()
		                            System.Single maxAngle = this.maxAngle

		                            if (single3 > maxAngle)
                                        goto INSN_1845164AA
                                    endif
		                            System.Single local60 = single3 * 180
		                            return True
		                        endif
                                
		                    endif
                            
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger/CameraPosition
	System.Void .ctor()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z
		this.direction.z = single
		this.maxDistance = 0.5
		this.maxAngle = 45

		base..ctor()
		return


