Type: HitReaction


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction
	System.Boolean get_inProgress()
		RootMotion.FinalIK.HitReaction/HitPointEffector[] effectorHitPoints = this.effectorHitPoints
		ulong local2 = 0
		System.Int32 length = effectorHitPoints.Length

		if (local2 < length)
		    RootMotion.FinalIK.HitReaction/HitPointEffector hitPointEffector = effectorHitPoints[local2]

		    System.Boolean inProgress = hitPointEffector.inProgress

		    if (inProgress != False)
                goto INSN_1850DC5F9
            endif
		    local2 += 1
		endif
        
		RootMotion.FinalIK.HitReaction/HitPointBone[] boneHitPoints = this.boneHitPoints
		System.Int32 length2 = boneHitPoints.Length

		if (local2 >= length2)
            goto INSN_1850DC610
        endif
		RootMotion.FinalIK.HitReaction/HitPointBone hitPointBone = boneHitPoints[local2]

		System.Boolean inProgress2 = hitPointBone.inProgress

		if (inProgress2 != False)
            goto INSN_1850DC5F9
        endif
		local2 += 1

		INSN_1850DC5F9:
		return True

		INSN_1850DC610:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction
	System.Void OnModifyOffset()
		RootMotion.FinalIK.HitReaction/HitPointEffector[] effectorHitPoints = this.effectorHitPoints
		ulong local2 = 0
		System.Int32 length = effectorHitPoints.Length

		if (local2 < length)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		    RootMotion.FinalIK.HitReaction/HitPointEffector hitPointEffector = effectorHitPoints[local2]
		    System.Single weight = this.weight
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		    hitPointEffector.Apply(solver, weight) //(IKSolverFullBodyBiped solver, Single weight)
		    local2 += 1
		endif
        
		RootMotion.FinalIK.HitReaction/HitPointBone[] boneHitPoints = this.boneHitPoints
		System.Int32 length2 = boneHitPoints.Length

		if (local2 >= length2)
            goto INSN_1850DC528
        endif
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		RootMotion.FinalIK.HitReaction/HitPointBone hitPointBone = boneHitPoints[local2]
		System.Single weight2 = this.weight
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK2.solver

		hitPointBone.Apply(solver2, weight2) //(IKSolverFullBodyBiped solver, Single weight)
		local2 += 1

		INSN_1850DC528:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction
	System.Void Hit(UnityEngine.Collider collider, UnityEngine.Vector3 force, UnityEngine.Vector3 point)
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBodyBipedIK, local6) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.HitReaction/HitPointEffector[] effectorHitPoints = this.effectorHitPoints
		    ulong local9 = 0
		    System.Int32 length = effectorHitPoints.Length

		    if (local9 < length)
		        RootMotion.FinalIK.HitReaction/HitPointEffector hitPointEffector = effectorHitPoints[local9]
		        UnityEngine.Collider collider = hitPointEffector.collider

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		        if (boolean2 != False)
		            System.Single single = point.z
		            System.Single single2 = force.z

		            hitPointEffector.Hit()
		        endif
                
		        local9 += 1
		    endif
            
		    RootMotion.FinalIK.HitReaction/HitPointBone[] boneHitPoints = this.boneHitPoints
		    System.Int32 length2 = boneHitPoints.Length

		    if (local9 >= length2)
                goto INSN_1850DC424
            endif
		    RootMotion.FinalIK.HitReaction/HitPointBone hitPointBone = boneHitPoints[local9]
		    UnityEngine.Collider collider2 = hitPointBone.collider

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		    if (boolean3 == False)
                goto INSN_1850DC3E4
            endif
		    System.Single single3 = point.z
		    System.Single single4 = force.z

		    hitPointBone.Hit()

		    INSN_1850DC3E4:
		    local9 += 1
		endif
        

		UnityEngine.Debug.LogError("No IK assigned in HitReaction") //(Object message)
		return

		INSN_1850DC424:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction
	System.Void .ctor()

		base..ctor()
		return


