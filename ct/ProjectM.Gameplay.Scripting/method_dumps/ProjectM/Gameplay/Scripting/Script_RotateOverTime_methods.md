Type: Script_RotateOverTime


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RotateOverTime
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Gameplay.Scripting.RotateOverTimeData>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RotateOverTime
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single rotationAngle = this.RotationAngle
		ulong local5 = 0
		ProjectM.Gameplay.Scripting.RotationTarget target = this.Target
		ProjectM.Gameplay.Scripting.RotationType type = this.Type
		ProjectM.CurveReference rotationCurve = this.RotationCurve
		System.Boolean useCustomDuration = this.UseCustomDuration
		System.Single customDuration = this.CustomDuration
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.RotateOverTimeData>()

		if (this.Target == 2)

		    ProjectM.BuffComponent component = base.GetComponent<ProjectM.BuffComponent>()
		    ulong local16 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component, local16) //(Object x, Object y)

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent<ProjectM.RotationImpairBuff>(entity) //(Entity entity)

		        if (boolean3 == False)

		            System.Boolean boolean4 = .AddComponent<ProjectM.RotationImpairBuff>(entity) //(Entity entity)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RotateOverTime
	System.Void .ctor()

		base..ctor()
		return


