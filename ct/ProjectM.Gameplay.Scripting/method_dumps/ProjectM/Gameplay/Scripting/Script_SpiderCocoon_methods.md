Type: Script_SpiderCocoon


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		ulong local6 = 0
		System.Single spawnChance = this.SpawnChance
		System.Boolean isProximityActivated = this.IsProximityActivated
		System.Single isProximityActivatedChance = this.IsProximityActivatedChance
		System.Single proximityRadius = this.ProximityRadius
		System.Single proximityActivationTime = this.ProximityActivationTime
		ProjectM.PrefabGuidComponent lifetimeBuff = this.LifetimeBuff

		System.Int32 guidHash = lifetimeBuff.GuidHash
		ProjectM.Sequencer.SequenceField activatedSequence = this.ActivatedSequence

		ProjectM.SequenceGUID sequenceGUID = activatedSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local18 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.SpiderCocoonSpawns_DataServer> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.SpiderCocoonSpawns_DataServer>()
		System.Collections.Generic.List`1<ProjectM.PrefabGuidComponent> spawnList = this.SpawnList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)

		    System.Int32 index = local5.Index

		    System.Int32 int32 = .Add(index) //(T elem)
		endif
        

		.Dispose()

		if (local29 != 0)
            goto INSN_182515CD3
        endif
		return
		throw new System.NullReferenceException()

		INSN_182515CD3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon
	System.Void .ctor()

		base..ctor()
		return


