Type: EntityCommandBufferSafe


	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void .ctor(Unity.Collections.Allocator label)
		ulong local2 = 0

		..ctor(label) //(Allocator label)
		this.Unsafe = local2
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void .ctor(Unity.Entities.EntityCommandBuffer commandBuffer)
		this.Unsafe = constant1
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void Dispose()

		this.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void AssertEntitySpawnedWithinECB(Unity.Entities.Entity entity)

		System.String string = System.String.Format("SafeCommandBuffer - Accessed entity was not created in this command buffer. Such entity access is Unsafe! {0},{1}", "SafeCommandBuffer - Accessed entity was not created in this command buffer. Such entity access is Unsafe! {0},{1}", "SafeCommandBuffer - Accessed entity was not created in this command buffer. Such entity access is Unsafe! {0},{1}") //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	Unity.Entities.Entity CreateEntity()

		Unity.Entities.Entity entity = this.CreateEntity()
		return entity



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	Unity.Entities.Entity CreateEntity(Unity.Entities.EntityArchetype archetype)

		Unity.Entities.Entity entity = this.CreateEntity(archetype) //(EntityArchetype archetype)
		return entity



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	Unity.Entities.Entity Instantiate(Unity.Entities.Entity e)

		Unity.Entities.Entity entity = this.Instantiate(e) //(Entity e)
		return entity



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void DestroyEntity(Unity.Entities.Entity e)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		this.DestroyEntity(e) //(Entity e)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	Unity.Entities.DynamicBuffer`1<T> AddBuffer(Unity.Entities.Entity e)

		e.AssertEntitySpawnedWithinECB()

		[instruction error - managed method being called is null]
		this.Unsafe = 
		return this



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	Unity.Entities.DynamicBuffer`1<T> SetBuffer(Unity.Entities.Entity e)

		e.AssertEntitySpawnedWithinECB()

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .SetBuffer(e) //(Entity e)
		this.Unsafe = constant4
		return this



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void AppendToBuffer(Unity.Entities.Entity e, T element)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)
		  = .
		  = .
		  = .

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void AddComponent(Unity.Entities.Entity e, T component)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void AddComponent(Unity.Entities.Entity e)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		this.AddComponent(e) //(Entity e)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void AddComponent(Unity.Entities.Entity e, Unity.Entities.ComponentType componentType)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		this.AddComponent(e, componentType) //(Entity e, ComponentType componentType)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void AddComponent(Unity.Entities.Entity e, Unity.Entities.ComponentTypes componentTypes)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)
		  = componentTypes.
		  = componentTypes.
		  = componentTypes.

		this.AddComponent()
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void SetComponent(Unity.Entities.Entity e, T component)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void RemoveComponent(Unity.Entities.Entity e)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		this.RemoveComponent(e) //(Entity e)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void RemoveComponent(Unity.Entities.Entity e, Unity.Entities.ComponentType componentType)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)

		this.RemoveComponent(e, componentType) //(Entity e, ComponentType componentType)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void RemoveComponent(Unity.Entities.Entity e, Unity.Entities.ComponentTypes componentTypes)

		this.AssertEntitySpawnedWithinECB(e) //(Entity entity)
		  = componentTypes.
		  = componentTypes.
		  = componentTypes.

		this.RemoveComponent()
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void RemoveComponent(Unity.Entities.EntityQuery entityQuery, Unity.Entities.ComponentTypes componentTypes)
		  = componentTypes.
		  = componentTypes.
		  = componentTypes.

		this.RemoveComponent(entityQuery, componentTypes) //(EntityQuery entityQuery, ComponentTypes componentTypes)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void AddComponent(Unity.Entities.EntityQuery entityQuery, Unity.Entities.ComponentType componentType)

		this.AddComponent()
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void AddComponent(Unity.Entities.EntityQuery entityQuery, Unity.Entities.ComponentTypes types)
		  = types.
		  = types.
		  = types.

		this.AddComponent(entityQuery, types) //(EntityQuery entityQuery, ComponentTypes types)
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void AddComponent(Unity.Entities.EntityQuery entityQuery)

		this.AddComponent()
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void RemoveComponent(Unity.Entities.EntityQuery entityQuery, Unity.Entities.ComponentType componentType)

		this.RemoveComponent()
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void RemoveComponent(Unity.Entities.EntityQuery entityQuery)

		this.RemoveComponent()
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void DestroyEntity(Unity.Entities.EntityQuery entityQuery)

		this.DestroyEntity()
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void Playback(Unity.Entities.EntityManager mgr)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	System.Void Playback(Unity.Entities.ExclusiveEntityTransaction mgr)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: EntityCommandBufferSafe
	EntityCommandBufferSafe/ParallelWriter AsParallelWriter()

		Unity.Entities.EntityCommandBuffer/ParallelWriter parallelWriter = .AsParallelWriter()
		this.Unsafe = constant2
		return this


