Type: <>c__DisplayClass_UpdateServantHealthAndDamage


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Health& health, ProjectM.UnitStats& unitStats, ProjectM.PrefabGUID& prefabGUID, ProjectM.ServantPower& servantPower, ProjectM.ServantPowerConstants& servantPowerConstants)

		System.Single totalPower = .GetTotalPower()

		[instruction error - managed method being called is null]
		ProjectM.ServantPowerSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> orAddModificationsBuffer = .GetOrAddModificationsBuffer()
		System.Single value = health.Value
		System.UInt16 _Identifier = health.MaxHealth._Identifier

		[instruction error - managed method being called is null]
		System.UInt16 _Identifier2 = health.MaxHealth._Identifier

		[instruction error - managed method being called is null]

		.Set()

		if (<>4__this != 0)
		    health.Value = value
		endif
        

		System.Single totalPower2 = .GetTotalPower()

		[instruction error - managed method being called is null]
		ProjectM.ServantPowerSystem <>4__this2 = this.<>4__this
		totalPower = totalPower2

		Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> orAddModificationsBuffer2 = .GetOrAddModificationsBuffer()

		.Set()
		ProjectM.ServantPowerSystem <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> orAddModificationsBuffer3 = .GetOrAddModificationsBuffer()

		.Set()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage
	System.Void ReadFromDisplayClass(ProjectM.ServantPowerSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.CurveCollection curveMap = displayClass.curveMap
		this.curveMap = curveMap
		ProjectM.ServantPowerSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage
	System.Void WriteToDisplayClass(ProjectM.ServantPowerSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.curveMap = constant1
		ProjectM.ServantPowerSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0
		ulong local8 = 0

		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()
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
		  = .

		ProjectM.PrefabGUID prefabGUID = .For()

		T t3 = .For()
		  = .

		T t4 = .For()
		  = .

		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage <>c__DisplayClass_UpdateServantHealthAndDamage = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_UpdateServantHealthAndDamage.OriginalLambdaBody()

		.WriteBack()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local4 = 0

		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_health._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_unitStats._typeIndex
		System.Int32 _typeIndex3 = runtimes.runtime_prefabGUID._typeIndex
		System.Int32 _typeIndex4 = runtimes.runtime_servantPower._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage
	System.Void ScheduleTimeInitialize(ProjectM.ServantPowerSystem componentSystem, ProjectM.ServantPowerSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.CurveCollection curveMap = displayClass.curveMap
		this.curveMap = curveMap
		ProjectM.ServantPowerSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


