Type: OffsetLimits


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier/OffsetLimits
	System.Void Apply(RootMotion.FinalIK.IKEffector e, UnityEngine.Quaternion rootRotation)

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		System.Single single = e.positionOffset.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		ulong local8 = 0
		System.Boolean boolean = this.x

		if (local8 < this.spring)

		    if (boolean != False)

		        System.Single single2 = this.SpringAxis()
		    endif
            

		    if (this.y == False)
                goto INSN_184517D3E
            endif

		    System.Single single3 = this.SpringAxis()

		    INSN_184517D3E:

		    if (this.z == False)
                goto INSN_184517DC2
            endif

		    System.Single single4 = this.SpringAxis()
		else

		    if (boolean != False)
		        System.Single maxX = this.maxX
		        System.Single minX = this.minX

		        System.Single single5 = UnityEngine.Mathf.Clamp(local8, minX, maxX) //(Single value, Single min, Single max)
		    endif
            

		    if (this.y == False)
                goto INSN_184517DA2
            endif
		    System.Single maxY = this.maxY
		    System.Single minY = this.minY

		    System.Single single6 = UnityEngine.Mathf.Clamp(local8, minY, maxY) //(Single value, Single min, Single max)

		    INSN_184517DA2:

		    if (this.z == False)
                goto INSN_184517DC2
            endif
		    System.Single maxZ = this.maxZ
		    System.Single minZ = this.minZ

		    System.Single single7 = UnityEngine.Mathf.Clamp(single6, minZ, maxZ) //(Single value, Single min, Single max)
		endif
        

		INSN_184517DC2:

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		System.Single single8 = vector32.z
		e.positionOffset.z = single8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier/OffsetLimits
	System.Single SpringAxis(System.Single value, System.Single min, System.Single max)

		if (value > min)

		    if (max <= value)
		    endif
            
		    min = value
		    ulong local6 = 0

		    if (min > value)
                goto INSN_184517E80
            endif
		    min = local4

		    System.Single single = UnityEngine.Mathf.Clamp(min, local6, min) //(Single value, Single min, Single max)
		endif
        
		min = value
		return min

		INSN_184517E80:
		min = max

		System.Single single2 = UnityEngine.Mathf.Clamp(min, value, min) //(Single value, Single min, Single max)
		return single2



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier/OffsetLimits
	System.Single Spring(System.Single value, System.Single limit, System.Boolean negative)
		ulong local4 = 0
		System.Single local5 = value * this.spring

		if (negative == False)
		    limit = value

		    System.Single single = UnityEngine.Mathf.Clamp(local5, local4, limit) //(Single value, Single min, Single max)
		    single = value
		    return single
		endif
        
		limit = value

		System.Single single2 = UnityEngine.Mathf.Clamp(local5, local4, limit) //(Single value, Single min, Single max)
		return single2



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier/OffsetLimits
	System.Void .ctor()

		base..ctor()
		return


