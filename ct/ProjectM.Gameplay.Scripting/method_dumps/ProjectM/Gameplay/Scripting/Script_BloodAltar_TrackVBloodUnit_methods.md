Type: Script_BloodAltar_TrackVBloodUnit


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit_Server>()
		ProjectM.Sequencer.SequenceField sequence = this.Sequence

		if (sequence != 0)

		    ProjectM.SequenceGUID sequenceGUID = sequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		else

		    [instruction error - managed method being called is null]
		endif
        
		ProjectM.WeakAssetReference`1<ProjectM.BuffComponent> inCombatBuff = this.InCombatBuff

		ProjectM.PrefabGUID prefabGUID = inCombatBuff.GetPrefabGUID()

		System.Boolean boolean3 = inCombatBuff.AddComponentData<ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit_Client>()

		Unity.Entities.DynamicBuffer`1<ProjectM.BuffComponent> dynamicBuffer = inCombatBuff.AddBuffer<ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit_Entry>(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit
	System.Void .ctor()
		this.RemoveEffectDistance = 10
		this.RemoveBuffDistance = 6

		base..ctor()
		return


