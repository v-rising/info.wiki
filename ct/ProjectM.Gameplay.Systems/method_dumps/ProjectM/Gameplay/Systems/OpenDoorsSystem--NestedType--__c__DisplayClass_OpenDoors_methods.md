Type: <>c__DisplayClass_OpenDoors


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.OpenDoorsBuffer>& doorBuffer, ProjectM.OpenDoors& openDoorsInVicinity, Unity.Transforms.Rotation& rotation)
		ulong local5 = 0

		T item = .Item
		  = .

		Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircle()

		System.Int32 length = .Length

		if (length > 0)

		    System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		    if (boolean != False)

		        T item2 = .Item

		        if (item2 != 0)
                    goto INSN_181BBFBBB
                endif
		    endif
            
		    ulong local17 = 0

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_181BBFBB3
            endif

		    T item3 = .Item

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_181BBFB3F
            endif

		    T item4 = .Item
		      = .
		      = .
		      = .
		      = .

		    if ( != 0)
                goto INSN_181BBFB3F
            endif

		    T item5 = .Item
		      = .

		    T item6 = .Item
		      = .

		    Unity.Mathematics.float3 float3 = Unity.Mathematics.math.forward()
		    System.Single single = float3.z

		    Unity.Mathematics.float2 normalFromRotation = ProjectM.Tiles.TileUtility.GetNormalFromRotation()
		    ulong local29 = 0

		    Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalizesafe()
		      =  * .
		    ulong local35 = 0

		    if (constant53 <= local35)
                goto INSN_181BBFA21
            endif

		    INSN_181BBFA21:
		      =  * .
		      =  * .

		    System.Boolean boolean3 = ProjectM.DoorUtility.ShouldOpenLeft()

		    .set_Item()
		    ulong local38 = 0

		    System.Int32 length3 = doorBuffer.Length

		    if (local17 >= length3)
                goto INSN_181BBFB29
            endif

		    ProjectM.OpenDoorsBuffer item7 = doorBuffer.Item

		    [instruction error - managed method being called is null]

		    if (item7 != 0)
                goto INSN_181BBFB5C
            endif
		    local38 += 1

		    System.Int32 length4 = doorBuffer.Length

		    INSN_181BBFB29:

		    System.Int32 int32 = doorBuffer.Add(entity) //(T elem)

		    INSN_181BBFB3F:
		    local17 += 1

		    System.Int32 length5 = .Length

		    INSN_181BBFB5C:

		    INSN_181BBFBB3:

		    INSN_181BBFBBB:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.OpenDoorsSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.CollisionDetection collision = displayClass.collision
		this.collision = collision
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.OpenDoorsSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.collision = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.OpenDoors> runtime_openDoorsInVicinity = runtimes.runtime_openDoorsInVicinity
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.OpenDoors openDoors = .For(local6) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.OpenDoorsSystem componentSystem, ProjectM.Gameplay.Systems.OpenDoorsSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(OpenDoorsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant15
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantData> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.ServantData>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_ServantData_1 = constant18
		this._ComponentDataFromEntity_ServantData_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Door> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Door>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Door_2 = constant22
		this._ComponentDataFromEntity_Door_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TilePosition>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_TilePosition_3 = constant24
		this._ComponentDataFromEntity_TilePosition_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000015AE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors <>c__DisplayClass_OpenDoors = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors>()
		return


