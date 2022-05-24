Type: EntityManagerExtensions


	Generated Pseudocode:

	Declaring Type: EntityManagerExtensions
	static System.Boolean TryGetComponentData(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, T& component)

		System.Boolean boolean = entityManager.HasComponent(entity) //(Entity entity)

		if (boolean != False)
		      = boolean.

		    T componentData = .GetComponentData()
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    component. = constant5
		    component. = 
		    component. = constant5
		    component. = 
		    component. = constant5
		    component. = 
		    component. = constant5
		    component. = 
		    component. = constant5
		    component. = 
		    component. = constant5
		    component. = 
		    component. = 0
		else
		    ulong local8 = 0
		endif
        
		return local8



	Generated Pseudocode:

	Declaring Type: EntityManagerExtensions
	static System.Boolean TryGetBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<T>& buffer)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		      = boolean.

		    [instruction error - managed method being called is null]
		    buffer.m_Buffer = constant5
		    return True
		endif
        
		ulong local4 = 0
		buffer.m_Buffer = local4
		buffer. = local4
		return local4



	Generated Pseudocode:

	Declaring Type: EntityManagerExtensions
	static T GetComponentObject(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		T componentObject = .GetComponentObject(entity) //(Entity entity)
		return componentObject


