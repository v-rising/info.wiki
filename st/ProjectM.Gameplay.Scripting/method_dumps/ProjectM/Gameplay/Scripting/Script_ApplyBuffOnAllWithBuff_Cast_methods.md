Type: Script_ApplyBuffOnAllWithBuff_Cast


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAllWithBuff_Cast
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buffRequired = this.BuffRequired
		ulong local5 = 0
		ProjectM.Scripting.HitFilter hitFilter = this.HitFilter

		System.Int32 guidHash = buffRequired.GuidHash
		ProjectM.PrefabGuidComponent buffToApply = this.BuffToApply

		System.Int32 guidHash2 = buffToApply.GuidHash
		System.Single radius = this.Radius

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAllWithBuff_Cast_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAllWithBuff_Cast
	System.Void .ctor()
		this.Radius = 5

		base..ctor()
		return


