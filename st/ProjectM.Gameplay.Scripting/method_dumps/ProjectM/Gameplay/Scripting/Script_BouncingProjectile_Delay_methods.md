Type: Script_BouncingProjectile_Delay


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BouncingProjectile_Delay
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_BouncingProjectile_Delay_DataServer>(entity, local4) //(Entity entity, T componentData)

		System.Boolean boolean2 = .HasComponent<ProjectM.HitTrigger>(entity) //(Entity entity)

		if (boolean2 == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.HitTrigger> dynamicBuffer = .AddBuffer<ProjectM.HitTrigger>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BouncingProjectile_Delay
	System.Void .ctor()

		base..ctor()
		return


