Type: MoveWithCurveSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveWithCurveSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 20 = 20
		System.Int32 4 = 4

		..ctor(20, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local2 = 0
		this._ThisFrameState = local1
		System.Int32 20 = 20
		System.Int32 4 = 4

		..ctor(20, 4) //(Int32 initialCapacity, Allocator allocator)
		this._LastFrameState = local2

		Unity.Entities.World world = base.World

		ProjectM.CurveCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollectionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.ModificationSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = orCreateSystem2
		ulong local9 = 0
		System.Int32 20 = 20
		System.Int32 4 = 4

		..ctor(20, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local10 = 0
		this._MovementCurves = local9

		..ctor(1, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._Id = local10
		Unity.Collections.NativeArray`1<System.Int32> nativeArray = this._Id
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveWithCurveSystem
	System.Void OnDestroy()

		.Dispose()
		throw new System.MissingMethodException()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveWithCurveSystem
	ProjectM.AddMovementCurveEntry GetAddMovementCurveEntry()
		this. = 
		this.m_StatePtr = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveWithCurveSystem
	System.Void OnUpdate()
		ulong local2 = 0

		Unity.Core.TimeData time = base.Time

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TargetDirection>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Movement>()
		ProjectM.CurveCollectionSystem _CurveCollectionSystem = this._CurveCollectionSystem

		[instruction error - managed method being called is null]
		Unity.Collections.NativeList`1<ProjectM.MovementCurveEntry> _MovementCurves = this._MovementCurves
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem

		ProjectM.ModificationStructure modificationStruct = .GetModificationStruct()
		Unity.Collections.NativeList`1<ProjectM.MoveWithCurveSystem/CurveState> _ThisFrameState = this._ThisFrameState

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Jobs.JobHandle dependency = .Dependency

		.ScheduleTimeInitialize()
		  = dependency.
		  = dependency.
		  = dependency.
		  = dependency.
		  = dependency.
		  = dependency.
		  = dependency.
		  = dependency.
		  = dependency.
		  = dependency.
		  = dependency.
		  = dependency.

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.MoveWithCurveSystem/ProjectM.<>c__DisplayClass_MoveWithCurveJob>()

		base.set_Dependency()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveWithCurveSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveWithCurveSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


