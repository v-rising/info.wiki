Type: DebugAttachSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugAttachSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AttachedDepth>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Attached>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant15

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugAttachSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		while (local2 < )

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		    System.String string = System.String.Format("{0} (Entity: {1}, PrefabGuid: {2})", debugName, debugName, local13) //(String format, Object arg0, Object arg1, Object arg2)

		    System.String string2 = System.String.Concat(string, " has AttachedDepth but no Attached.") //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    local2 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local18 != 0)
            goto INSN_1849C0385
        endif
		return

		INSN_1849C0385:



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugAttachSystem
	System.String GetNameAndPrefabGuid(Unity.Entities.Entity entity)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager2, entity) //(EntityManager entityManager, Entity entity)

		System.String string = System.String.Format("{0} (Entity: {1}, PrefabGuid: {2})", debugName, debugName, local10) //(String format, Object arg0, Object arg1, Object arg2)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugAttachSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugAttachSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


