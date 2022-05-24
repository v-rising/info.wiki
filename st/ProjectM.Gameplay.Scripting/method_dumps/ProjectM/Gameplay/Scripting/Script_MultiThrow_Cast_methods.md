Type: Script_MultiThrow_Cast


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.PrefabGuidComponent throwComponent = this.ThrowComponent
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(throwComponent, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent throwComponent2 = this.ThrowComponent

		    System.Int32 guidHash = throwComponent2.GuidHash
		    System.Single offsetAngle = this.OffsetAngle
		    System.Single minRange = this.MinRange
		    System.Single local15 = offsetAngle * 0.017453292
		    System.Single randomAngle = this.RandomAngle
		    System.Single local17 = randomAngle * 0.017453292
		    System.Int32 count = this.Count
		    System.Boolean individualRandom = this.IndividualRandom
		    System.Boolean useAimDirection = this.UseAimDirection
		    minRange = local14
		    minRange = local15

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast_DataServer>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast
	System.Void .ctor()
		this.Count = 4
		this.MinRange = 1
		this.MaxRange = 3.5
		this.IndividualRandom = True

		base..ctor()
		return


