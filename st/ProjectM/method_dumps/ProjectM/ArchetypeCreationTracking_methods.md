Type: ArchetypeCreationTracking


	Generated Pseudocode:

	Declaring Type: ProjectM.ArchetypeCreationTracking
	static System.String Start(Unity.Entities.World world)
		  = .
		throw new System.NullReferenceException()

		if (local2 == 0)
		      = .
		    ProjectM.ArchetypeCreationTracking/State state = new ProjectM.ArchetypeCreationTracking/State()

		    state..ctor()

		    System.Int32 archetypeCount = ProjectM.ArchetypeCreationTracking.GetArchetypeCount(world) //(World world)
		    ulong local7 = 0
		    state.ArchetypeCountOnStart = archetypeCount

		    System.Single time = UnityEngine.Time.time
		    state.StartTime = time
		    throw new System.NullReferenceException()

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    .StartArchetypeCreationTracking()
		    ulong local13 = 0
		    return local13
		endif
        
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("Archetype creation tracking already running for world ", Name, ", end the previous one first!") //(String str0, String str1, String str2)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ArchetypeCreationTracking
	static System.String End(Unity.Entities.World world)
		  = .
		throw new System.NullReferenceException()

		if (local1 != 0)

		    ProjectM.ArchetypeCreationTracking.DumpInternal(world) //(World world)
		      = .

		    System.Boolean boolean = .Remove(world) //(TKey key)
		    ulong local4 = 0
		    return local4
		endif
        
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("No archetype creation tracking running for world ", Name, ", nothing to end!") //(String str0, String str1, String str2)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ArchetypeCreationTracking
	static System.String Dump(Unity.Entities.World world)
		  = .
		throw new System.NullReferenceException()

		if (local1 != 0)

		    ProjectM.ArchetypeCreationTracking.DumpInternal(world) //(World world)
		    ulong local3 = 0
		    return local3
		endif
        
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("No archetype creation tracking running for world ", Name, ", nothing to dump!") //(String str0, String str1, String str2)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ArchetypeCreationTracking
	static System.Int32 GetArchetypeCount(Unity.Entities.World world)
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		.GetAllArchetypes(local2) //(NativeList`1 allArchetypes)

		System.Int32 length = .Length

		.Dispose()

		if (constant14 == 0)
		    return length
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ArchetypeCreationTracking
	static System.Void DumpInternal(Unity.Entities.World world)
		ulong local2 = 0
		ulong local3 = 0
		  = .

		ProjectM.ArchetypeCreationTracking/State item = .Item

		Unity.Entities.EntityManager entityManager = world.EntityManager

		Unity.Collections.NativeArray`1<System.Int32> archetypeCreationsPerType = .GetArchetypeCreationsPerType()
		ulong local10 = 0
		System.Int64 local12 = 1
		System.UInt32 local13 = local12 + 1

		..ctor()

		if ( > local3)
		    local3.m_value = local3
		    local3 += 1
		    System.Int32 4 = 4
		    System.Int32 8 = 8
		endif
        

		Unity.Collections.NativeSortExtension.Sort<ProjectM.ArchetypeCreationTracking/Entry>(local10) //(NativeArray`1 array)

		System.Int32 archetypeCount = ProjectM.ArchetypeCreationTracking.GetArchetypeCount(world) //(World world)
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.Single startTime = item.StartTime
		ulong local20 = 0

		System.Single time = UnityEngine.Time.time

		System.String string = System.String.Format("Start time: {0}, End time: {1}", stringBuilder, stringBuilder) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)
		System.Int32 archetypeCountOnStart = item.ArchetypeCountOnStart

		System.String string2 = System.String.Format("Start archetype count: {0}, End archetype count: {1}, Diff: {2}", archetypeCountOnStart, archetypeCountOnStart, archetypeCountOnStart) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string2) //(String value)
		System.Func`2<ProjectM.ArchetypeCreationTracking/Entry,System.Int32> <>9__7_0 = ProjectM.ArchetypeCreationTracking/<>c.<>9__7_0

		if (<>9__7_0 != 0)
            goto INSN_18493900B
        endif
		ProjectM.ArchetypeCreationTracking/<>c <>c = ProjectM.ArchetypeCreationTracking/<>c.<>9
		System.Func`2<ProjectM.ArchetypeCreationTracking/Entry,System.Int32> func = new System.Func`2<ProjectM.ArchetypeCreationTracking/Entry,System.Int32>()

		func..ctor(<>c, {'<DumpInternal>b__7_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.ArchetypeCreationTracking/<>c.<>9 = func

		INSN_18493900B:

		System.Int32 int32 = System.Linq.Enumerable.Sum<ProjectM.ArchetypeCreationTracking/Entry>()

		System.String string3 = System.String.Format("Archetype creations tracked (sum of values below): {0}", int32) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string3) //(String value)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine()

		while (local3 < )

		    if (local10 != 0)

		        System.Type type = Unity.Entities.TypeManager.GetType(local10) //(Int32 typeIndex)

		        System.String fullName = type.FullName

		        System.String string4 = System.String.Format("{0}: {1}", fullName, local43) //(String format, Object arg0, Object arg1)

		        System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string4) //(String value)
		        local3 += 1
		    endwhile
            
		    System.String Name = world.<Name>k__BackingField

		    System.String string5 = System.String.Concat("ArchetypeCreationDump", Name) //(String str0, String str1)

		    System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath(string5) //(String name)

		    System.String string6 = stringBuilder.ToString()

		    System.IO.File.WriteAllText(dumpFilePath, string6) //(String path, String contents)

		    System.String string7 = System.String.Concat("Archetype creation analysis written to: ", dumpFilePath) //(String str0, String str1)

		    UnityEngine.Debug.Log(string7) //(Object message)
		    ulong local58 = 0

		    System.String tempPath = System.IO.Path.GetTempPath()

		    UnityEngine.Application.OpenURL(tempPath) //(String url)
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()

		    if (local62 != 0)
                goto INSN_18493922C
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18493922C:



	Generated Pseudocode:

	Declaring Type: ProjectM.ArchetypeCreationTracking
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<Unity.Entities.World,ProjectM.ArchetypeCreationTracking/State> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.World,ProjectM.ArchetypeCreationTracking/State>()

		dictionary..ctor()
		. = dictionary


