Type: DestroyTagChildrenSystemBase


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyTagChildrenSystemBase
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local2[0] = componentType
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1849CC0BE
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._Query = constant22
		return
		throw new System.NullReferenceException()

		INSN_1849CC0BE:



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyTagChildrenSystemBase
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    Unity.Entities.Entity current = .Current

		    this.DestroyChildrenRecursive(current) //(Entity parent)
		endif
        
		local3 += 1

		.Dispose()

		if (constant21 != 0)
            goto INSN_1849CC272
        endif

		if (local3 == 0)
            goto INSN_1849CC241
        endif
		System.Int32 -1 = 4294967295

		if ( != 77)
            goto INSN_1849CC241
        endif

		INSN_1849CC241:
		throw new System.MissingMethodException()

		if (constant28 != 0)
            goto INSN_1849CC27D
        endif
		return

		INSN_1849CC272:

		INSN_1849CC27D:



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyTagChildrenSystemBase
	System.Void DestroyChildrenRecursive(Unity.Entities.Entity parent)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.DestroyState>(parent) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.DestroyState componentData = this.GetComponentData<ProjectM.DestroyState>(parent) //(Entity entity)

		    if (componentData != 0)
                goto INSN_1849CBF9C
            endif
		endif
        

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.AttachedBuffer>(parent) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1849CBD7D
        endif
		ulong local13 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = this.GetBuffer<ProjectM.AttachedBuffer>(local13) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1849CBD75
        endif

		T item = .Item
		  = .

		this.DestroyChildrenRecursive()
		ulong local20 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.DestroyState>(local20) //(Entity entity)

		if (boolean3 != False)
            goto INSN_1849CBD0F
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyState>()
		ulong local27 = 0

		..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		.AddComponents()

		INSN_1849CBD0F:

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		System.Boolean boolean4 = .AddComponent<Unity.Entities.DestroyTag>()
		ulong local32 = 0

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = this.GetBuffer<ProjectM.AttachedBuffer>(local32) //(Entity entity)
		local3 += 1

		System.Int32 length2 = .Length

		INSN_1849CBD75:

		INSN_1849CBD7D:

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		System.Boolean boolean5 = this.HasComponent<Unity.Entities.LinkedEntityGroup>(parent) //(Entity entity)

		if (boolean5 == False)
            goto INSN_1849CBF8C
        endif
		ulong local40 = 0

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer3 = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local40) //(Entity entity)

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_1849CBF8C
        endif

		Unity.Entities.LinkedEntityGroup item2 = .Item

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1849CBF6F
        endif

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		System.Boolean boolean6 = this.Exists()

		if (boolean6 == False)
            goto INSN_1849CBF6F
        endif

		this.DestroyChildrenRecursive()

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		System.Boolean boolean7 = this.HasComponent<ProjectM.DestroyState>()

		if (boolean7 != False)
            goto INSN_1849CBF26
        endif

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyState>()
		ulong local59 = 0

		..ctor(componentType3, componentType4) //(ComponentType a, ComponentType b)

		.AddComponents()

		INSN_1849CBF26:

		Unity.Entities.EntityManager entityManager14 = .EntityManager

		System.Boolean boolean8 = .AddComponent<Unity.Entities.DestroyTag>()
		ulong local64 = 0

		Unity.Entities.EntityManager entityManager15 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer4 = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local64) //(Entity entity)

		INSN_1849CBF6F:
		local3 += 1

		System.Int32 length4 = .Length

		INSN_1849CBF8C:

		INSN_1849CBF9C:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyTagChildrenSystemBase
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyTagChildrenSystemBase
	System.Void OnCreateForCompiler()

		base..ctor()
		return


