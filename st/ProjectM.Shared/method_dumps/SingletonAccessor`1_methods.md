Type: SingletonAccessor`1


	Generated Pseudocode:

	Declaring Type: SingletonAccessor`1
	static SingletonAccessor`1<T> Create(Unity.Entities.EntityManager entityManager)
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		if ( == 1)
		endif
        

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		entityManager.m_EntityDataAccess = constant18
		return entityManager
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SingletonAccessor`1
	System.Boolean HasSingleton()

		System.Int32 int32 = this.CalculateEntityCount()
		System.Boolean local3 = int32 == 1
		return local3



	Generated Pseudocode:

	Declaring Type: SingletonAccessor`1
	T GetSingleton()

		T singleton = this.GetSingleton()
		return singleton



	Generated Pseudocode:

	Declaring Type: SingletonAccessor`1
	Unity.Entities.Entity GetSingletonEntity()

		Unity.Entities.Entity singletonEntity = this.GetSingletonEntity()
		return singletonEntity



	Generated Pseudocode:

	Declaring Type: SingletonAccessor`1
	System.Void Dispose()

		this.Dispose()
		return


