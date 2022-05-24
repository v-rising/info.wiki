Type: CheckBadDestroyTagsSystem_Check


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_Check
	System.String get__Name()
		System.String _Name = this.<_Name>k__BackingField
		return _Name



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_Check
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag existingSystem = world.GetExistingSystem<ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag>()
		this._CheckBadDestroyTagsSystem_AddTag = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		[instruction error - managed method being called is null]
		this._UnverifiedDestroyed = constant16
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_Check
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		System.Int32 int32 = .CalculateEntityCount()
		ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag _CheckBadDestroyTagsSystem_AddTag = this._CheckBadDestroyTagsSystem_AddTag

		if (_CheckBadDestroyTagsSystem_AddTag.NumOfDestroyedEntitiesThisFrame != int32)
		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> destroyedEntities = _CheckBadDestroyTagsSystem_AddTag.DestroyedEntities
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    while (local3 < )

		        System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		        if (boolean == False)

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.DestroyData>()
		            System.Object[] local18 = new System.Object[5]

		            System.String _Name = this._Name
		            local18[0] = _Name
		            local18[1] = _Name
		            local18[2] = local20

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.String debugName = UnsafeEntityManagerUtility.GetDebugName()
		            local18[3] = debugName
		            local18[4] = local25

		            System.String string = System.String.Format("{0} Entity: {1} Prefab: {2} Name: {3} Reason: {4} has been destroyed at the wrong place in the frame. It is not allowed to add destroy tags between the DestroyTagGroup and DestroyGroup.", local18) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        local3 += 1
		    endwhile
            
		    throw new System.MissingMethodException()

		    if (local29 != 0)
                goto INSN_182945D89
            endif
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182945D89:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_Check
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_Check
	System.Void OnCreateForCompiler()

		base..ctor()
		return


