Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ServantCoffinstation& station, ProjectM.CastleWorkstation& castleWorkstation, ProjectM.EditableTileModel& editableTileModel)
		ulong local5 = 0
		System.Int32 96 = 96

		System.Boolean boolean = this.TryGetValue()
		ProjectM.ServantCoffinstationUpdateSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean2 = <>4__this.HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(entity) //(Entity entity)

		if (boolean2 != False)
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this2 = this.<>4__this
		    ulong local16 = 0

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.CastleBuilding.CastleHeartConnection componentData = <>4__this2.GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(local16) //(Entity entity)
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this3 = this.<>4__this
		      = componentData.

		    Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		    if (boolean3 != False)

		        System.Boolean isProcessing = entityManager3.IsProcessing
		    endif
            

		    if (constant32 != 3)
                goto INSN_180641BD5
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this4 = this.<>4__this

		    Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantData>()

		    if (boolean4 == False)
                goto INSN_180641BD5
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this5 = this.<>4__this
		    ulong local30 = 0

		    Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer = <>4__this5.GetBuffer<ProjectM.StationBonusBuffer>(local30) //(Entity entity)

		    if (this.buildCostsDisabled == local5)
                goto INSN_180641B31
            endif

		    INSN_180641B31:
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this6 = this.<>4__this
		    ProjectM.GameDataSystem _GameDataSystem = <>4__this6._GameDataSystem

		    System.Single progressSpeedMultiplier = castleWorkstation.GetProgressSpeedMultiplier()

		    if ( != local5)
                goto INSN_180641BB0
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this7 = this.<>4__this

		    Unity.Core.TimeData time = <>4__this7.Time
		    System.Single local41 = progressSpeedMultiplier * time.DeltaTime
		    station.ConvertionProgress = local41

		    INSN_180641BB0:
		    System.Single convertionProgress = station.ConvertionProgress
		    station.ConvertionProgress = constant42

		    INSN_180641BD5:

		    if (constant44 != 7)
                goto INSN_180641D19
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this8 = this.<>4__this

		    Unity.Entities.EntityManager entityManager6 = <>4__this8.EntityManager
		    Unity.Entities.Entity _Entity = station.ConnectedServant._Entity

		    System.Boolean boolean5 = <>4__this8.HasComponent<ProjectM.Dead>(_Entity) //(Entity entity)

		    if (boolean5 != False)
                goto INSN_180641CC3
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this9 = this.<>4__this

		    Unity.Entities.EntityManager entityManager7 = <>4__this9.EntityManager
		    Unity.Entities.Entity _Entity2 = station.ConnectedServant._Entity

		    System.Boolean boolean6 = <>4__this9.Exists(_Entity2) //(Entity entity)

		    if (boolean6 == False)
                goto INSN_180641CC3
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this10 = this.<>4__this

		    Unity.Entities.EntityManager entityManager8 = <>4__this10.EntityManager
		    Unity.Entities.Entity _Entity3 = station.ConnectedServant._Entity

		    System.Boolean boolean7 = <>4__this10.HasComponent<ProjectM.Behaviours.BehaviourTreeState>(_Entity3) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_180641D19
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this11 = this.<>4__this

		    Unity.Entities.EntityManager entityManager9 = <>4__this11.EntityManager
		    Unity.Entities.Entity _Entity4 = station.ConnectedServant._Entity

		    ProjectM.Behaviours.BehaviourTreeState componentData2 = <>4__this11.GetComponentData<ProjectM.Behaviours.BehaviourTreeState>(_Entity4) //(Entity entity)
		    station.ConnectedServantState = componentData2

		    INSN_180641CC3:

		    System.Boolean boolean8 = this.TryGetValue()
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this12 = this.<>4__this
		    ulong local67 = 0

		    Unity.Entities.EntityManager entityManager10 = <>4__this12.EntityManager

		    ProjectM.Behaviours.BehaviourTreeState componentData3 = <>4__this12.GetComponentData<ProjectM.Behaviours.BehaviourTreeState>(local67) //(Entity entity)

		    INSN_180641D19:

		    if (constant59 != 9)
                goto INSN_1806420B8
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this13 = this.<>4__this

		    Unity.Entities.EntityManager entityManager11 = <>4__this13.EntityManager

		    System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantData>()

		    if (boolean9 == False)
                goto INSN_1806420B8
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this14 = this.<>4__this
		    ulong local75 = 0

		    Unity.Entities.EntityManager entityManager12 = <>4__this14.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer2 = <>4__this14.GetBuffer<ProjectM.StationBonusBuffer>(local75) //(Entity entity)

		    if (this.buildCostsDisabled != local5)
                goto INSN_180641DDD
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this15 = this.<>4__this
		    ProjectM.GameDataSystem _GameDataSystem2 = <>4__this15._GameDataSystem

		    System.Single progressSpeedMultiplier2 = castleWorkstation.GetProgressSpeedMultiplier()

		    INSN_180641DDD:

		    if ( != local5)
                goto INSN_180641E10
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this16 = this.<>4__this

		    Unity.Core.TimeData time2 = <>4__this16.Time
		    System.Single local86 = progressSpeedMultiplier2 * time2.DeltaTime
		    station.ConvertionProgress = local86

		    INSN_180641E10:
		    System.Single convertionProgress2 = station.ConvertionProgress
		    station.ConvertionProgress = local5
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this17 = this.<>4__this
		    ulong local89 = 0

		    Unity.Entities.EntityManager entityManager13 = <>4__this17.EntityManager

		    Unity.Transforms.Translation componentData4 = <>4__this17.GetComponentData<Unity.Transforms.Translation>(local89) //(Entity entity)
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this18 = this.<>4__this
		      = componentData4.
		    ulong local93 = 0

		    Unity.Entities.EntityManager entityManager14 = <>4__this18.EntityManager

		    ProjectM.Team componentData5 = <>4__this18.GetComponentData<ProjectM.Team>(local93) //(Entity entity)
		    ProjectM.PrefabGUID convertFromUnit = station.ConvertFromUnit
		      = componentData5.

		    Unity.Entities.Entity item = this.Item
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this19 = this.<>4__this
		    ProjectM.PrefabGUID convertToUnit = station.ConvertToUnit

		    Unity.Entities.EntityManager entityManager15 = <>4__this19.EntityManager
		    System.Byte servantEyeColorIndex = station.ServantEyeColorIndex
		    System.Byte servantSeed = station.ServantSeed
		    Unity.Entities.Entity servantPerkCollectionEntity = this.servantPerkCollectionEntity
		    System.Int32 local107 = convertToUnit.GuidHash

		    Unity.Entities.Entity entity = ProjectM.ServantCoffinstationActionSystem.SpawnUnit()
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this20 = this.<>4__this
		    Unity.Entities.Entity _Entity5 = station.ConnectedServant._Entity

		    Unity.Entities.EntityManager entityManager16 = <>4__this20.EntityManager

		    System.Boolean boolean10 = <>4__this20.Exists(_Entity5) //(Entity entity)
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this21 = this.<>4__this

		    if (boolean10 != False)
                goto INSN_1806420EB
            endif

		    Unity.Entities.EntityManager entityManager17 = <>4__this21.EntityManager

		    System.Boolean boolean11 = <>4__this21.HasComponent<ProjectM.ServantEquipment>(entity) //(Entity entity)

		    if (boolean11 == False)
                goto INSN_1806420B8
            endif
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this22 = this.<>4__this

		    Unity.Entities.EntityManager entityManager18 = <>4__this22.EntityManager
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this23 = this.<>4__this
		    ulong local126 = 0

		    Unity.Entities.EntityManager entityManager19 = <>4__this23.EntityManager

		    ProjectM.ServantEquipment componentData6 = <>4__this23.GetComponentData<ProjectM.ServantEquipment>(local126) //(Entity entity)

		    <>4__this23.SetComponentData<ProjectM.ServantEquipment>()
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this24 = this.<>4__this

		    Unity.Entities.EntityManager entityManager20 = <>4__this24.EntityManager

		    ProjectM.InventoryUtilitiesServer.CopyInventory(entityManager20, entity, entity) //(EntityManager entityManager, Entity source, Entity target)

		    INSN_1806420B8:
		    return

		    INSN_1806420EB:

		    Unity.Entities.EntityManager entityManager21 = entityManager20.EntityManager
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this25 = this.<>4__this
		    ulong local141 = 0

		    Unity.Entities.EntityManager entityManager22 = <>4__this25.EntityManager

		    ProjectM.ServantEquipment componentData7 = <>4__this25.GetComponentData<ProjectM.ServantEquipment>(local141) //(Entity entity)

		    <>4__this25.SetComponentData<ProjectM.ServantEquipment>()
		    ProjectM.ServantCoffinstationUpdateSystem <>4__this26 = this.<>4__this

		    Unity.Entities.EntityManager entityManager23 = <>4__this26.EntityManager
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServantCoffinstationUpdateSystem/<>c__DisplayClass8_0& displayClass)
		this.prefabMap = constant1
		ProjectM.ServantCoffinstationUpdateSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		Unity.Entities.Entity servantPerkCollectionEntity = displayClass.servantPerkCollectionEntity
		this.servantPerkCollectionEntity = servantPerkCollectionEntity
		ProjectM.CurveCollection curveMap = displayClass.curveMap
		this.curveMap = curveMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServantCoffinstationUpdateSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.prefabMap = constant1
		ProjectM.ServantCoffinstationUpdateSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Boolean buildCostsDisabled = this.buildCostsDisabled
		displayClass.buildCostsDisabled = buildCostsDisabled
		Unity.Entities.Entity servantPerkCollectionEntity = this.servantPerkCollectionEntity
		displayClass.servantPerkCollectionEntity = servantPerkCollectionEntity
		ProjectM.CurveCollection curveMap = this.curveMap
		displayClass.curveMap = curveMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		System.Int32 120 = 120
		System.Int32 120 = 120
		ulong local5 = 0

		ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		T t2 = .For()
		  = .

		T t3 = .For()
		  = .
		  = .

		ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 120 = 120
		ulong local4 = 0

		ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_station._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_castleWorkstation._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServantCoffinstationUpdateSystem componentSystem, ProjectM.ServantCoffinstationUpdateSystem/<>c__DisplayClass8_0& displayClass)
		this.prefabMap = constant1
		ProjectM.ServantCoffinstationUpdateSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		Unity.Entities.Entity servantPerkCollectionEntity = displayClass.servantPerkCollectionEntity
		this.servantPerkCollectionEntity = servantPerkCollectionEntity
		ProjectM.CurveCollection curveMap = displayClass.curveMap
		this.curveMap = curveMap
		return


