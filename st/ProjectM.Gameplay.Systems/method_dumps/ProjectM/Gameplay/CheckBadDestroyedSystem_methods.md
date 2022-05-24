Type: CheckBadDestroyedSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyedSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Gameplay.EntityMetadataSystem existingSystem = world.GetExistingSystem<ProjectM.Gameplay.EntityMetadataSystem>()
		this._EntityMetadataSystem = existingSystem
		Unity.Entities.EntityQueryDesc[] local4 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.EntityMetadata>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Gameplay.EntitySpawnedMetadata>()
		local5[1] = componentType2
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local5) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1810E3CBA
            endif
		endif
        
		local4[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._UnverifiedDestroyed = constant29

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()

		INSN_1810E3CBA:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyedSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.Gameplay.EntityMetadataSystem _EntityMetadataSystem = this._EntityMetadataSystem
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Gameplay.EntityMetadataSystem/Metadata> _ActiveMetadatas = _EntityMetadataSystem._ActiveMetadatas
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		while (local3 < )

		    System.Boolean boolean = .TryGetValue()

		    if (boolean == False)
                goto INSN_1810E4076
            endif

		    System.Boolean boolean2 = .Remove()
		    System.Object[] local11 = new System.Object[5]

		    Unity.Entities.World world = base.World

		    System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)

		    if (isServerWorld == False)
		    endif
            
		    throw new System.IndexOutOfRangeException()
		    string local18 = local3 != 0 ? "SubScene " : ""
		    throw new System.IndexOutOfRangeException()
		    local11[2] = local19

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName()
		    local11[3] = debugName
		    local11[4] = local24

		    System.String string = System.String.Format("{0} {1}Entity: {2} {3} (PrefabGuid: {4}) has been destroyed without using DestroyTag. Use DestroyTag when destroying PrefabGuid entities so that we can properly react to their destruction.", local11) //(String format, Object[] args)

		    if (local3 != 0)
                goto INSN_1810E4037
            endif

		    System.String string2 = System.String.Concat("Error: ", string) //(String str0, String str1)
		    ulong local29 = 0

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    local3 += 1
		endwhile
        
		goto INSN_1810E40AA
        

		System.String string3 = System.String.Concat("Warning: ", local29) //(String str0, String str1)

		UnityEngine.Debug.LogWarning(string3) //(Object message)
		local3 += 1

		INSN_1810E4076:

		UnityEngine.Debug.LogError("EntityMetadata mismatch. Entity was destroyed incorrectly, but metadata did not exist.") //(Object message)
		local3 += 1

		INSN_1810E40AA:

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.EntityQuery _UnverifiedDestroyed = this._UnverifiedDestroyed

		.RemoveComponent<ProjectM.Gameplay.EntityMetadata>(_UnverifiedDestroyed) //(EntityQuery entityQuery)
		throw new System.MissingMethodException()

		if (local37 != 0)
            goto INSN_1810E4153
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_1810E4153:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyedSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyedSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


