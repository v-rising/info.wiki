Type: HitReactionVRIK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK
	System.Void OnModifyOffset()
		RootMotion.FinalIK.HitReactionVRIK/PositionOffset[] positionOffsets = this.positionOffsets
		ulong local2 = 0
		System.Int32 length = positionOffsets.Length

		if (local2 < length)
		    RootMotion.FinalIK.HitReactionVRIK/PositionOffset positionOffset = positionOffsets[local2]
		    System.Single weight = this.weight
		    UnityEngine.AnimationCurve[] offsetCurves = this.offsetCurves
		    RootMotion.FinalIK.VRIK vRIK = this.ik

		    positionOffset.Apply(vRIK, offsetCurves, weight) //(VRIK ik, AnimationCurve[] curves, Single weight)
		    local2 += 1
		endif
        
		RootMotion.FinalIK.HitReactionVRIK/RotationOffset[] rotationOffsets = this.rotationOffsets
		System.Int32 length2 = rotationOffsets.Length

		if (local2 >= length2)
            goto INSN_1850DC195
        endif
		RootMotion.FinalIK.HitReactionVRIK/RotationOffset rotationOffset = rotationOffsets[local2]
		System.Single weight2 = this.weight
		UnityEngine.AnimationCurve[] offsetCurves2 = this.offsetCurves
		RootMotion.FinalIK.VRIK vRIK2 = this.ik

		rotationOffset.Apply(vRIK2, offsetCurves2, weight2) //(VRIK ik, AnimationCurve[] curves, Single weight)
		local2 += 1

		INSN_1850DC195:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK
	System.Void Hit(UnityEngine.Collider collider, UnityEngine.Vector3 force, UnityEngine.Vector3 point)
		RootMotion.FinalIK.VRIK vRIK = this.ik
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(vRIK, local6) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.HitReactionVRIK/PositionOffset[] positionOffsets = this.positionOffsets
		    ulong local9 = 0
		    ulong local10 = 0
		    System.Int32 length = positionOffsets.Length

		    if (local10 < length)
		        RootMotion.FinalIK.HitReactionVRIK/PositionOffset positionOffset = positionOffsets[local9]
		        UnityEngine.Collider collider = positionOffset.collider

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(collider, collider) //(Object x, Object y)

		        if (boolean2 != False)
		            System.Single single = point.z
		            System.Single single2 = force.z

		            positionOffset.Hit()
		        endif
                
		        local9 += 1
		    endif
            
		    RootMotion.FinalIK.HitReactionVRIK/RotationOffset[] rotationOffsets = this.rotationOffsets
		    ulong local21 = 0
		    ulong local22 = 0
		    System.Int32 length2 = rotationOffsets.Length

		    if (local22 >= length2)
                goto INSN_1850DC090
            endif
		    RootMotion.FinalIK.HitReactionVRIK/RotationOffset rotationOffset = rotationOffsets[local21]
		    UnityEngine.Collider collider2 = rotationOffset.collider

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(collider2, collider) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_1850DC04E
            endif
		    System.Single single3 = point.z
		    System.Single single4 = force.z

		    rotationOffset.Hit()

		    INSN_1850DC04E:
		    local21 += 1
		endif
        

		UnityEngine.Debug.LogError("No IK assigned in HitReaction") //(Object message)
		return

		INSN_1850DC090:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK
	System.Void .ctor()

		base..ctor()
		return


