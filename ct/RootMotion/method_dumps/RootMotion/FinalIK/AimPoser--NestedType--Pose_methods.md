Type: Pose


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimPoser/Pose
	System.Boolean IsInDirection(UnityEngine.Vector3 d)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)
		    System.Single single = this.yaw
		    ulong local9 = 0

		    if (local9 < single)

		        if (local9 < this.pitch)

		            UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		            System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		            if (boolean2 != False)

		                UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		            endif
                    

		            System.Single single2 = UnityEngine.Vector3.Angle()
		            System.Single angleBuffer = this.angleBuffer

		            if (single2 > angleBuffer)
                        goto INSN_18510DDAD
                    endif
		            System.Single pitch = this.pitch

		            if (pitch >= 180)
                        goto INSN_18510DDA9
                    endif

		            UnityEngine.Vector3 up = UnityEngine.Vector3.up
		            System.Single single3 = this.direction.z

		            System.Single single4 = UnityEngine.Vector3.Angle()

		            UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		            System.Single single5 = d.z

		            System.Single single6 = UnityEngine.Vector3.Angle()
		            System.Single angleBuffer2 = this.angleBuffer

		            INSN_18510DDA9:
		        else
		            ulong local39 = 0
		        endif
                
		        return local39



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimPoser/Pose
	System.Void SetAngleBuffer(System.Single value)
		this.angleBuffer = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimPoser/Pose
	System.Void .ctor()
		this.visualize = True
		this.yaw = 75
		this.pitch = 45

		base..ctor()
		return


