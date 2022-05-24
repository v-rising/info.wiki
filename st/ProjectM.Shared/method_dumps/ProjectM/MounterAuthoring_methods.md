Type: MounterAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.MounterAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.MountSettingsAsset settings = this.Settings
		ulong local6 = 0

		if (local6 < settings.WalkMaxSpeeed)

		    if (local6 < settings.GallopMaxSpeed)

		        if (local6 < settings.MaxSpeedReverse)
		            ulong local7 = 0
		            ulong local9 = 0

		            ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()
		            System.UInt16 _Identifier = modifiableFloat._Identifier
		            ProjectM.MountSettingsAsset settings2 = this.Settings
		            System.Single deceleration = settings2.Deceleration
		            System.Single walkMaxSpeeed = settings2.WalkMaxSpeeed

		            ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.Create()
		            System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		            ProjectM.MountSettingsAsset settings3 = this.Settings
		            System.Single maxSpeedReverse = settings3.MaxSpeedReverse

		            ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.Create()
		            ProjectM.MountSettingsAsset settings4 = this.Settings
		            System.Single degallopSpeedThreshold = settings4.DegallopSpeedThreshold
		            System.Single destroyOnCollisionSpeedThreshold = settings4.DestroyOnCollisionSpeedThreshold

		            ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.Create()
		            ProjectM.MountSettingsAsset settings5 = this.Settings
		            System.Single jumpFromCliffsMaxAngle = settings5.JumpFromCliffsMaxAngle
		            System.Single local32 = jumpFromCliffsMaxAngle * 0.017453292
		            ProjectM.MountSettingsAsset settings6 = this.Settings

		            System.Boolean boolean = settings6.AddComponentData<ProjectM.Mounter>()
		            return
		        endif
                

		        UnityEngine.GameObject gameObject = base.gameObject

		        System.String name = gameObject.name

		        System.String string = System.String.Concat("Mounter max speeds must be non-negative! Prefab: ", name) //(String str0, String str1)

		        UnityEngine.Debug.LogError(string) //(Object message)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MounterAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Mounter>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MounterAuthoring
	System.Void .ctor()

		base..ctor()
		return


