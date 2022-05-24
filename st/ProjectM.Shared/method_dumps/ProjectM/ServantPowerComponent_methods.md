Type: ServantPowerComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerComponent
	ProjectM.ServantPowerData ConvertPowerAsset(ProjectM.Unit_StatsSettings_Asset asset)
		System.Func`2<ProjectM.Unit_StatsSettings_EditorData,System.Boolean> <>9__2_0 = ProjectM.ServantPowerComponent/<>c.<>9__2_0

		if (<>9__2_0 == 0)
		    ProjectM.ServantPowerComponent/<>c <>c = ProjectM.ServantPowerComponent/<>c.<>9
		    System.Func`2<ProjectM.Unit_StatsSettings_EditorData,System.Boolean> func = new System.Func`2<ProjectM.Unit_StatsSettings_EditorData,System.Boolean>()

		    func..ctor(<>c, {'<ConvertPowerAsset>b__2_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.ServantPowerComponent/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<ProjectM.Unit_StatsSettings_EditorData> iEnumerable = System.Linq.Enumerable.Where<ProjectM.Unit_StatsSettings_EditorData>()
		System.Func`2<ProjectM.Unit_StatsSettings_EditorData,ProjectM.ServantPowerData> <>9__2_1 = ProjectM.ServantPowerComponent/<>c.<>9__2_1

		if (<>9__2_1 != 0)
            goto INSN_18153993C
        endif
		ProjectM.ServantPowerComponent/<>c <>c2 = ProjectM.ServantPowerComponent/<>c.<>9
		System.Func`2<ProjectM.Unit_StatsSettings_EditorData,ProjectM.ServantPowerData> func2 = new System.Func`2<ProjectM.Unit_StatsSettings_EditorData,ProjectM.ServantPowerData>()

		func2..ctor(<>c2, {'<ConvertPowerAsset>b__2_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.ServantPowerComponent/<>c.<>9 = func2

		INSN_18153993C:

		System.Collections.Generic.IEnumerable`1<ProjectM.Unit_StatsSettings_EditorData> iEnumerable2 = System.Linq.Enumerable.Select<ProjectM.Unit_StatsSettings_EditorData, ProjectM.ServantPowerData>(iEnumerable, func2) //(IEnumerable`1 source, Func`2 selector)

		ProjectM.ServantPowerData servantPowerData = System.Linq.Enumerable.FirstOrDefault<ProjectM.ServantPowerData>()
		this. = constant58
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.ServantPower>()

		ProjectM.ServantPowerData servantPowerData = .ConvertPowerAsset()

		ProjectM.ServantPowerData servantPowerData2 = .ConvertPowerAsset()

		System.Boolean boolean2 = .AddComponentData<ProjectM.ServantPowerConstants>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ServantPower>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerComponent
	System.Void .ctor()

		base..ctor()
		return


