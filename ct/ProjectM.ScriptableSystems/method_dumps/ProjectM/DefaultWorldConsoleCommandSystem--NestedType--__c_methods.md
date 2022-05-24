Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	static System.Void .cctor()
		ProjectM.DefaultWorldConsoleCommandSystem/<>c enumeratorInstance = new ProjectM.DefaultWorldConsoleCommandSystem/<>c()

		enumeratorInstance..ctor()
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Void <OnCreateConsoleCommands>b__4_0(System.Int32 x, System.Int32 y)
		ulong local3 = 0

		System.Boolean fullScreen = UnityEngine.Screen.fullScreen
		x = y

		UnityEngine.Screen.SetResolution(x, x, fullScreen) //(Int32 width, Int32 height, Boolean fullscreen)
		ulong local6 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		graphicSettings.Resolution = x
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Void <OnCreateConsoleCommands>b__4_1(Engine.Console.ArgumentSuggestionCollection suggestions)
		ulong local2 = 0

		Unity.Entities.TypeManager/TypeInfo[] allTypes = Unity.Entities.TypeManager.GetAllTypes()
		ulong local4 = 0
		System.Int32 length = allTypes.Length

		if (local4 < length)
		    System.Int32 0 = 0
		     += 32
		     += allTypes

		    System.Type type = .Type
		    ulong local9 = 0

		    System.Boolean boolean = type.Equals(local9) //(Object obj)

		    if (boolean == False)

		        System.String name = type.Name

		        suggestions.AddSuggestion(name) //(String suggestion)
		    endif
            
		    local4 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.String <DumpQueryArchetypes>b__41_1(Unity.Entities.ComponentType q)

		System.Type managedType = .GetManagedType()

		System.String name = managedType.Name
		return name
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Int32 <DumpArchetypeInformation>b__43_0(ProjectM.DefaultWorldConsoleCommandSystem/ArchetypeInfo a)
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo,System.Int32> <>9__43_1 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__43_1

		if (<>9__43_1 == 0)
		    ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		    System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo,System.Int32> func = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo,System.Int32>()

		    func..ctor(<>c, {'<DumpArchetypeInformation>b__43_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 32
		    ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func
		endif
        

		System.Int32 int32 = System.Linq.Enumerable.Sum<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>()
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Int32 <DumpArchetypeInformation>b__43_1(ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo x)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Int32 <DumpArchetypeInformation>b__43_2(ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo x)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Int32 <DumpArchetypeInformation>b__43_3(ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo x)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Int32 <DumpComponentTypes>b__44_0(System.Collections.Generic.KeyValuePair`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>> kvp)
		TValue value = kvp.value
		  = .
		return value
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Int32 <DumpChunkAnalysis>b__49_0(System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount> x)
		TValue value = x.value
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Int32 <DumpChunkAnalysis>b__49_1(Unity.Entities.ComponentType x)
		System.Int32 local3 = x.TypeIndex

		Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local3) //(Int32 typeIndex)
		System.Int32 sizeInChunk = typeInfo.SizeInChunk
		return sizeInChunk



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.String <DumpChunkAnalysis>b__49_2(Unity.Entities.ComponentType x)

		System.Type managedType = .GetManagedType()

		System.String name = managedType.Name
		return name
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.String <DumpChunkAnalysis>b__49_3(System.String x)
		return x



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Boolean <DumpEntitySummaryForWorld>b__54_0(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)
		System.Boolean local2 = constant1 == 1
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Boolean <DumpEntitySummaryForWorld>b__54_1(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)
		System.Boolean local2 = constant1 == 2
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Boolean <DumpEntitySummaryForWorld>b__54_2(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)
		System.Boolean local2 = constant1 == 3
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Boolean <DumpEntitySummaryForWorld>b__54_3(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)
		System.Boolean local2 = constant1 == 4
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Boolean <DumpEntitySummaryForWorld>b__54_4(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)
		System.Boolean local2 = constant1 == 5
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Boolean <DumpEntitySummaryForWorld>b__54_5(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)
		System.Boolean local2 = constant1 == 6
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Boolean <DumpEntitySummaryForWorld>b__54_6(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)
		System.Boolean local2 = constant1 == 7
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.String <PrintData>b__55_0(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)

		System.String string = .ToString()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.String <PrintData>b__55_1(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)
		local2 = DumpCategory

		System.String string = local2.ToString()
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.String <PrintData>b__55_2(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)

		System.String string = x.ToString()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c
	System.Int32 <PrintData>b__55_4(ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry x)
		System.Int32 amount = x.Amount
		return amount


