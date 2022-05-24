Type: Inertia


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Inertia
	System.Void ResetBodies()
		ulong local1 = 0

		System.Single time = UnityEngine.Time.time
		RootMotion.FinalIK.Inertia/Body[] bodies = this.bodies
		this.lastTime = time
		ulong local4 = 0
		System.Int32 length = bodies.Length

		if (local4 < length)
		    RootMotion.FinalIK.Inertia/Body body = bodies[local4]

		    body.Reset()
		    local4 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Inertia
	System.Void OnModifyOffset()
		RootMotion.FinalIK.Inertia/Body[] bodies = this.bodies
		ulong local2 = 0
		System.Int32 length = bodies.Length

		if (local2 < length)
		    RootMotion.FinalIK.Inertia/Body body = bodies[local2]
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver
		    ulong local7 = 0
		    System.Single weight = this.weight

		    System.Single time = UnityEngine.Time.time

		    body.Update(solver, weight, time) //(IKSolverFullBodyBiped solver, Single weight, Single deltaTime)
		    local2 += 1
		endif
        
		RootMotion.FinalIK.OffsetModifier/OffsetLimits[] limits = this.limits
		System.Int32 length2 = limits.Length

		if (local2 >= length2)
            goto INSN_184FE161F
        endif
		RootMotion.FinalIK.OffsetModifier/OffsetLimits offsetLimits = limits[local2]
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK2.solver
		RootMotion.FinalIK.FullBodyBipedEffector effector = offsetLimits.effector

		RootMotion.FinalIK.IKEffector effector2 = solver2.GetEffector(effector) //(FullBodyBipedEffector effector)

		UnityEngine.Transform transform = base.transform

		UnityEngine.Quaternion rotation = .rotation

		offsetLimits.Apply()
		local2 += 1

		INSN_184FE161F:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Inertia
	System.Void .ctor()
		this.weight = 1

		base..ctor()
		return


