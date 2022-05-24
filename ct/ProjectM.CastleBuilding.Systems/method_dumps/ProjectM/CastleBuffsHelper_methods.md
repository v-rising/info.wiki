Type: CastleBuffsHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsHelper
	static System.Void ApplyBuff(ProjectM.PrefabGUID buffPrefabGUID, Unity.Entities.Entity target, Unity.Entities.Entity creator, ProjectM.PrefabCollectionSystem collectionSystem, ProjectM.BuffUtility/GetBuffComponentsFuncs getBuffComponentFuncs, EntityCommandBufferSafe spawnBuffer, EntityCommandBufferSafe destroyBuffer)
		System.Int32 local7 = buffPrefabGUID.GuidHash

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)
		    ulong local11 = 0
		    System.Int32 3 = 3

		    System.Boolean boolean2 = ProjectM.BuffUtility.TrySpawnBuff()

		    if (boolean2 == False)

		        System.String string = System.String.Format("Castle {0} couldn't be applied ", boolean2) //(String format, Object arg0)

		        UnityEngine.Debug.LogWarning(string) //(Object message)
		    endif
            
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsHelper
	static System.Void RemoveBuff(ProjectM.PrefabGUID buffPrefabGUID, Unity.Entities.Entity target, ProjectM.PrefabCollectionSystem collectionSystem, ProjectM.BuffUtility/GetBuffComponentsFuncs getBuffComponentFuncs, EntityCommandBufferSafe destroyBuffer)
		System.Int32 local5 = buffPrefabGUID.GuidHash
		ulong local6 = 0
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = collectionSystem._PrefabGuidToEntityMap

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.BuffUtility.TryRemoveBuff()

		    if (boolean2 == False)

		        System.String string = System.String.Format("Castle {0} couldn't be removed ", boolean2) //(String format, Object arg0)

		        UnityEngine.Debug.LogWarning(string) //(Object message)
		    endif
            
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsHelper
	System.Void .ctor()

		base..ctor()
		return


