Type: Shared


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RotateOverTime/Shared
	static System.Void UpdateRotation(ProjectM.Age& age, ProjectM.LifeTime& lifeTime, ProjectM.Gameplay.Scripting.RotateOverTimeData& data, ProjectM.CurveCollection curveCollection, Unity.Transforms.Rotation& rotation)

		if (data.UseCustomDuration != False)
		endif
        

		if (constant5 <= constant5)
            goto INSN_18379164B
        endif

		INSN_18379164B:
		ulong local6 = 0
		Unity.Mathematics.quaternion initialRotation = data.InitialRotation

		System.Single single = .Evaluate()
		System.Single local11 = single * data.RotationAngle
		System.Single local12 = local11 * 0.017453292
		System.Single local13 = local12 * 0.5
		single = local13
		single = local13
		ulong local15 = 0

		if (data.RotationType != 1)
            goto INSN_183791815
        endif

		INSN_183791815:

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.math.mul()
		return


