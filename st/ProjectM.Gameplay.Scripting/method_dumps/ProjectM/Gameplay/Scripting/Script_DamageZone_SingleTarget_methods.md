Type: Script_DamageZone_SingleTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitTarget> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitTarget>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions> dynamicBuffer2 = .AddBuffer<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions>(entity) //(Entity entity)
		System.Collections.Generic.List`1<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions_Editor> hits = this.Hits
		ulong local8 = 0

		while (local8 < )
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = hits._items
		    T t = _items[local8]

		    System.Int32 int32 = t.Convert()
		    System.Collections.Generic.List`1<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions_Editor> hits2 = this.Hits
		    ulong local15 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = hits2._items
		    ulong local17 = 0
		    T t2 = _items2[local8]

		    ProjectM.GameplayEventId gameplayEventId = local15.Convert()
		    System.Collections.Generic.List`1<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions_Editor> hits3 = this.Hits
		    ulong local21 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions> buffer = local21.GetBuffer<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions>(local17) //(Entity entity)

		    System.Int32 int322 = local21.Add(local17) //(T elem)
		    System.Collections.Generic.List`1<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions_Editor> hits4 = this.Hits
		    local8 += 1
		    local8 += 32
		endwhile
        

		System.Boolean boolean = local8.AddComponentData<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_Shared>()
		ulong local28 = 0

		System.Boolean boolean2 = local8.AddComponentData<ProjectM.Scripting.ScriptSpawn>(entity, local28) //(Entity entity, T componentData)
		ulong local30 = 0

		System.Boolean boolean3 = local8.AddComponentData<ProjectM.Scripting.ScriptUpdate>(entity, local30) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_Shared>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget
	System.Void .ctor()

		base..ctor()
		return


