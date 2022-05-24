Type: FinalizePersistenceLoadSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.FinalizePersistenceLoadSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._PersistenceDebuggingSingleton = constant10
		Unity.Entities.EntityQueryDesc[] local4 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local5[0] = componentType
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local5) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_182262195
            endif
		endif
        
		local4[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._LoadedTagQuery = constant26

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()

		INSN_182262195:



	Generated Pseudocode:

	Declaring Type: ProjectM.FinalizePersistenceLoadSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FinalizePersistenceLoadSystem
	System.Void OnUpdate()

		Unity.Entities.World world = base.World
		System.String Name = world.<Name>k__BackingField

		System.Boolean boolean = System.String.Equals(Name, "PersistenceTest") //(String a, String b)

		if (boolean == False)

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        Unity.Entities.EntityQuery _LoadedTagQuery = this._LoadedTagQuery

		        .AddComponent<ProjectM.FinalizePersistenceLoadSystem/LoadedFromPersistenceTag>(_LoadedTagQuery) //(EntityQuery entityQuery)
		    endif
            

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.EntityQuery _LoadedTagQuery2 = this._LoadedTagQuery

		    .RemoveComponent<ProjectM.PersistenceV2/LoadedTag>(_LoadedTagQuery2) //(EntityQuery entityQuery)
		    return
		endif
        

		System.Boolean boolean3 = base.HasSingleton<ProjectM.FinalizePersistenceLoadSystem/KeepDataAfterPersistenceTestSingleton>()

		System.Int32 int32 = .CalculateEntityCount()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.EntityQuery _LoadedTagQuery3 = this._LoadedTagQuery

		if (boolean3 == False)
            goto INSN_182262393
        endif

		.AddComponent<ProjectM.FinalizePersistenceLoadSystem/LoadedFromPersistenceTag>(_LoadedTagQuery3) //(EntityQuery entityQuery)

		INSN_182262393:

		.DestroyEntity(_LoadedTagQuery3) //(EntityQuery entityQuery)

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		Unity.Entities.EntityQuery _LoadedTagQuery4 = this._LoadedTagQuery

		.RemoveComponent<ProjectM.PersistenceV2/LoadedTag>(_LoadedTagQuery4) //(EntityQuery entityQuery)

		System.String string = System.String.Format("PersistenceV2 - Load Test Completed. Save file had {0} entities in it.", entityManager4) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FinalizePersistenceLoadSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FinalizePersistenceLoadSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


