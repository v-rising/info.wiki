Type: InsideBuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.PrefabGuidComponent exitBuff = this.ExitBuff
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(exitBuff, local7) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent exitBuff2 = this.ExitBuff

		    System.Int32 guidHash = exitBuff2.GuidHash
		endif
        

		System.Boolean boolean2 = .AddComponentData<ProjectM.InsideBuff>(entity, local4) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.WillBeSimulated<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<ProjectM.Velocity>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<ProjectM.TargetDirection>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideBuffAuthoring
	System.Void .ctor()

		base..ctor()
		return


