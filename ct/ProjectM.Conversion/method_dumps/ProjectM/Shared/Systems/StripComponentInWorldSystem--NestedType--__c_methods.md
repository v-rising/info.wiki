Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c
	static System.Void .cctor()

		if (constant1 == 0)
		endif
        
		ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c enumeratorInstance = new ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c()

		enumeratorInstance..ctor()
		ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c
	System.Int32 <DumpArchetypeInformation>b__17_0(ProjectM.Shared.Systems.StripComponentInWorldSystem/ArchetypeInfo a)
		System.Func`2<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo,System.Int32> <>9__17_1 = ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c.<>9__17_1

		if (<>9__17_1 == 0)
		    ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c <>c = ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c.<>9
		    System.Func`2<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo,System.Int32> func = new System.Func`2<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo,System.Int32>()

		    func..ctor(<>c, {'<DumpArchetypeInformation>b__17_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c.<>9 = func
		endif
        

		System.Int32 int32 = System.Linq.Enumerable.Sum<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo>()
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c
	System.Int32 <DumpArchetypeInformation>b__17_1(ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo x)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c
	System.String <DumpArchetypeInformation>b__17_2(ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo x)

		System.Type managedType = x.GetManagedType()

		System.String name = managedType.Name
		return name
		throw new System.NullReferenceException()


