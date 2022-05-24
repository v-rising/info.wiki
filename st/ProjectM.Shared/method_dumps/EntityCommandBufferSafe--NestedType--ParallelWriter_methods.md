Type: ParallelWriter


	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	System.Void .ctor(Unity.Entities.EntityCommandBuffer/ParallelWriter commandBuffer)
		this.Unsafe = constant1
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	System.Void AssertEntitySpawnedWithinECB(Unity.Entities.Entity entity)

		System.String string = System.String.Format("SafeCommandBuffer - Accessed entity was not created in this command buffer. Such entity access is Unsafe! {0},{1}", "SafeCommandBuffer - Accessed entity was not created in this command buffer. Such entity access is Unsafe! {0},{1}", "SafeCommandBuffer - Accessed entity was not created in this command buffer. Such entity access is Unsafe! {0},{1}") //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	Unity.Entities.Entity CreateEntity(System.Int32 sortKey, Unity.Entities.EntityArchetype archetype)

		Unity.Entities.Entity entity = this.CreateEntity(sortKey, archetype) //(Int32 sortKey, EntityArchetype archetype)
		return entity



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	Unity.Entities.Entity CreateEntity(System.Int32 sortKey)

		Unity.Entities.Entity entity = this.CreateEntity(sortKey) //(Int32 sortKey)
		return entity



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	Unity.Entities.Entity Instantiate(System.Int32 sortKey, Unity.Entities.Entity e)

		Unity.Entities.Entity entity = this.Instantiate(sortKey, e) //(Int32 sortKey, Entity e)
		return entity



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	System.Void DestroyEntity(System.Int32 sortKey, Unity.Entities.Entity e)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		this.DestroyEntity(sortKey, e) //(Int32 sortKey, Entity e)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	System.Void AddComponent(System.Int32 sortKey, Unity.Entities.Entity e, T component)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		this.CheckWriteAccess()

		Unity.Entities.EntityCommandBufferChain* threadChain = this.ThreadChain
		//UNKNOWN CLASS OFFSET READ HERE
		  = .

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	System.Void AddComponent(System.Int32 sortKey, Unity.Entities.Entity e, Unity.Entities.ComponentType componentType)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		this.AddComponent(sortKey, e, componentType) //(Int32 sortKey, Entity e, ComponentType componentType)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	System.Void AddComponent(System.Int32 sortKey, Unity.Entities.Entity e, Unity.Entities.ComponentTypes types)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)
		  = types.
		  = types.
		  = types.

		this.AddComponent()
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	Unity.Entities.DynamicBuffer`1<T> AddBuffer(System.Int32 sortKey, Unity.Entities.Entity e)
		System.Int32 local3 = e.Index

		sortKey.AssertEntitySpawnedWithinECB()

		sortKey.CheckWriteAccess()

		Unity.Entities.EntityCommandBufferChain* threadChain = sortKey.ThreadChain
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]
		this.Unsafe = constant10
		return this



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	System.Void RemoveComponent(System.Int32 sortKey, Unity.Entities.Entity e)
		ulong local3 = 0

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)
		  = local3.

		this.RemoveComponent()
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	System.Void RemoveComponent(System.Int32 sortKey, Unity.Entities.Entity e, Unity.Entities.ComponentType componentType)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		this.RemoveComponent(sortKey, e, componentType) //(Int32 sortKey, Entity e, ComponentType componentType)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe/ParallelWriter
	System.Void RemoveComponent(System.Int32 sortKey, Unity.Entities.Entity e, Unity.Entities.ComponentTypes types)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)
		  = types.
		  = types.
		  = types.

		this.RemoveComponent()
		return


