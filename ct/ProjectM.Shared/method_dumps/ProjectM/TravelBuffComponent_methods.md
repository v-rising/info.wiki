Type: TravelBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local6 = 0
		local5 = local8

		System.Boolean boolean = local6.AddComponentData<ProjectM.TravelBuff>()

		if (this.ManuallySetupInCode == False)
		    local5 = local17
		    local5 = local18

		    System.Boolean boolean2 = local6.AddComponentData<ProjectM.TravelBuffSpawn>()
		endif
        

		System.Boolean boolean3 = local6.AddComponentData<ProjectM.Age>()

		System.Boolean boolean4 = local6.AddComponentData<ProjectM.LifeTime>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.TravelBuff>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.LifeTime>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffComponent
	System.Void .ctor()
		this.Duration = 1
		this.MinDuration = 1
		this.Height = 1
		this.MaxHeightDiff = 6
		this.ExtraDistanceAllowed = 1
		this.MinRange = 3
		this.MaxRange = 3
		this.RotationMode = 1

		base..ctor()
		return


