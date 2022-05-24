Type: EntityDiffTracking


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDiffTracking
	static System.String Start(Unity.Entities.World world)
		  = .
		throw new System.NullReferenceException()

		if (local1 == 0)
		      = .
		    ProjectM.EntityDiffTracking/State state = new ProjectM.EntityDiffTracking/State()

		    state..ctor()
		    System.Int32 4 = 4

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> entities = ProjectM.EntityDiffTracking.GetEntities()
		    ulong local6 = 0
		    state.StartEntities = constant30

		    System.Single time = UnityEngine.Time.time
		    state.StartTime = time
		    throw new System.NullReferenceException()
		    ulong local9 = 0
		    return local9
		endif
        
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("Entity diff tracking already running for world ", Name, ", end the previous one first!") //(String str0, String str1, String str2)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDiffTracking
	static System.String Dump(Unity.Entities.World world)
		  = .
		throw new System.NullReferenceException()

		if (local1 != 0)

		    ProjectM.EntityDiffTracking.DumpInternal(world) //(World world)
		    ulong local3 = 0
		    return local3
		endif
        
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("No entity diff tracking running for world ", Name, ", nothing to dump!") //(String str0, String str1, String str2)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDiffTracking
	static System.String End(Unity.Entities.World world)
		  = .
		throw new System.NullReferenceException()

		if (local1 != 0)

		    ProjectM.EntityDiffTracking.DumpInternal(world) //(World world)
		      = .

		    ProjectM.EntityDiffTracking/State item = .Item
		    throw new System.MissingMethodException()
		      = .

		    System.Boolean boolean = .Remove(world) //(TKey key)
		    ulong local6 = 0
		    return local6
		endif
        
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("No entity diff tracking running for world ", Name, ", nothing to end!") //(String str0, String str1, String str2)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDiffTracking
	static System.Void AppendEntities(System.Text.StringBuilder builder, System.Collections.Generic.List`1<Unity.Entities.Entity> entities, Unity.Entities.World world)
		. = 18446744073709551614
		ulong local3 = 0
		ProjectM.EntityDiffTracking/<>c__DisplayClass5_0 enumeratorInstance = new ProjectM.EntityDiffTracking/<>c__DisplayClass5_0()

		enumeratorInstance..ctor()
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Int32>()

		dictionary..ctor()
		System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,System.Int32>()

		dictionary2..ctor()
		System.Int32 32 = 32
		System.Int32 _size = entities._size

		if (local3 < _size)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = entities._items
		     local11 = _items[]

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.PrefabGUID>()

		    if (boolean == False)

		        Unity.Entities.EntityManager entityManager2 = world.EntityManager

		        Unity.Entities.EntityArchetype entityArchetype = UnsafeEntityManagerUtility.GetEntityArchetype()

		        ProjectM.EntityDiffTracking.Bump<Unity.Entities.EntityArchetype>(dictionary2, entityArchetype) //(Dictionary`2 dictionary, T item)
		        local3 += 1
		         += 8
		    endif
            

		    Unity.Entities.EntityManager entityManager3 = world.EntityManager

		    ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>()
		    System.Int32 local21 = componentData.GuidHash

		    ProjectM.EntityDiffTracking.Bump<ProjectM.PrefabGUID>()
		    local3 += 1
		     += 8
		endif
        

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		enumeratorInstance.prefabCollectionSystem = existingSystem
		System.Func`2<System.Collections.Generic.KeyValuePair`2<ProjectM.PrefabGUID,System.Int32>,<>f__AnonymousType0`2<System.String,System.Int32>> func = new System.Func`2<System.Collections.Generic.KeyValuePair`2<ProjectM.PrefabGUID,System.Int32>,<>f__AnonymousType0`2<System.String,System.Int32>>()

		func..ctor(enumeratorInstance, {'<AppendEntities>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Collections.Generic.IEnumerable`1<System.Collections.Generic.KeyValuePair`2<ProjectM.PrefabGUID,System.Int32>> iEnumerable = System.Linq.Enumerable.Select<System.Collections.Generic.KeyValuePair`2<ProjectM.PrefabGUID,System.Int32>, <>f__AnonymousType0`2<System.String,System.Int32>>(dictionary, func) //(IEnumerable`1 source, Func`2 selector)
		System.Func`2<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,System.Int32>,<>f__AnonymousType0`2<System.String,System.Int32>> <>9__5_1 = ProjectM.EntityDiffTracking/<>c.<>9__5_1

		if (<>9__5_1 != 0)
            goto INSN_1825014D1
        endif
		ProjectM.EntityDiffTracking/<>c <>c = ProjectM.EntityDiffTracking/<>c.<>9
		System.Func`2<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,System.Int32>,<>f__AnonymousType0`2<System.String,System.Int32>> func2 = new System.Func`2<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,System.Int32>,<>f__AnonymousType0`2<System.String,System.Int32>>()

		func2..ctor(<>c, {'<AppendEntities>b__5_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.EntityDiffTracking/<>c.<>9 = func2

		INSN_1825014D1:

		System.Collections.Generic.IEnumerable`1<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,System.Int32>> iEnumerable2 = System.Linq.Enumerable.Select<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,System.Int32>, <>f__AnonymousType0`2<System.String,System.Int32>>(dictionary2, func2) //(IEnumerable`1 source, Func`2 selector)

		System.Collections.Generic.IEnumerable`1<<>f__AnonymousType0`2<System.String,System.Int32>> iEnumerable3 = System.Linq.Enumerable.Concat<<>f__AnonymousType0`2<System.String,System.Int32>>(iEnumerable, iEnumerable2) //(IEnumerable`1 first, IEnumerable`1 second)
		System.Func`2<<>f__AnonymousType0`2<System.String,System.Int32>,System.Int32> <>9__5_2 = ProjectM.EntityDiffTracking/<>c.<>9__5_2

		if (<>9__5_2 != 0)
            goto INSN_1825015A2
        endif
		ProjectM.EntityDiffTracking/<>c <>c2 = ProjectM.EntityDiffTracking/<>c.<>9
		System.Func`2<<>f__AnonymousType0`2<System.String,System.Int32>,System.Int32> func3 = new System.Func`2<<>f__AnonymousType0`2<System.String,System.Int32>,System.Int32>()

		func3..ctor(<>c2, {'<AppendEntities>b__5_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.EntityDiffTracking/<>c.<>9 = func3

		INSN_1825015A2:

		System.Linq.IOrderedEnumerable`1<<>f__AnonymousType0`2<System.String,System.Int32>> iOrderedEnumerable = System.Linq.Enumerable.OrderByDescending<<>f__AnonymousType0`2<System.String,System.Int32>, System.Int32>(iEnumerable3, func3) //(IEnumerable`1 source, Func`2 keySelector)

		if (local3 >= local34)
            goto INSN_1825015FE
        endif
		local3 += local3

		if (local3 == local34)
            goto INSN_1825016FA
        endif
		local3 += 1

		INSN_1825015FE:
		  = local3.

		if (local3 == 0)
            goto INSN_18250172E
        endif

		if (local3 < local37)
		    local3 += local3

		    if (local3 == local37)
                goto INSN_182501714
            endif
		    local3 += 1
		endif
        
		  = local3.
		  = local3.
		  = local3.

		System.String string = System.String.Format("{0}: {1}", func3, local39) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder = .AppendLine(string) //(String value)
		endwhile
    
		goto INSN_18250178B
    
		string += string
		stringBuilder += constant114

		INSN_182501714:
		string += string
		stringBuilder += constant114

		INSN_18250172E:

		if (local3 == 0)
        goto INSN_18250175B
    endif

		INSN_18250175B:

		if (local44 != 0)
        goto INSN_182501791
    endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18250178B:
		throw new System.NullReferenceException()

		INSN_182501791:



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDiffTracking
	static System.Void DumpInternal(Unity.Entities.World world)
		ulong local2 = 0
		ulong local3 = 0
		  = .

		ProjectM.EntityDiffTracking/State item = .Item
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> entities = ProjectM.EntityDiffTracking.GetEntities()
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> startEntities = item.StartEntities

		System.Collections.Generic.IEnumerable`1<Unity.Entities.Entity> iEnumerable = System.Linq.Enumerable.Except<Unity.Entities.Entity>(entities, entities) //(IEnumerable`1 first, IEnumerable`1 second)

		System.Collections.Generic.List`1<Unity.Entities.Entity> list = System.Linq.Enumerable.ToList<Unity.Entities.Entity>(iEnumerable) //(IEnumerable`1 source)
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.Single startTime = item.StartTime
		ulong local14 = 0

		System.Single time = UnityEngine.Time.time

		System.String string = System.String.Format("Start time: {0}, End time: {1}", stringBuilder, stringBuilder) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)
		System.Int32 m_Length = item.StartEntities.m_Length

		System.String string2 = System.String.Format("Start entity count: {0}, end entity count: {1}", m_Length, local21) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string2) //(String value)

		System.Int32 int32 = System.Linq.Enumerable.Count<Unity.Entities.Entity>(list) //(IEnumerable`1 source)

		System.String string3 = System.String.Format("New entities (sum of values below): {0}", int32) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string3) //(String value)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine()

		ProjectM.EntityDiffTracking.AppendEntities(stringBuilder, list, world) //(StringBuilder builder, List`1 entities, World world)
		System.String Name = world.<Name>k__BackingField

		System.String string4 = System.String.Concat("EntityDiffDump", Name) //(String str0, String str1)

		System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath(string4) //(String name)

		System.String string5 = stringBuilder.ToString()

		System.IO.File.WriteAllText(dumpFilePath, string5) //(String path, String contents)

		System.String string6 = System.String.Concat("Entity diff analysis written to: ", dumpFilePath) //(String str0, String str1)

		UnityEngine.Debug.Log(string6) //(Object message)
		ulong local44 = 0

		System.String tempPath = System.IO.Path.GetTempPath()

		UnityEngine.Application.OpenURL(tempPath) //(String url)
		throw new System.MissingMethodException()

		if (startTime == 0)
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDiffTracking
	static Unity.Collections.NativeArray`1<Unity.Entities.Entity> GetEntities(Unity.Entities.World world, Unity.Collections.Allocator allocator)
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.Exclude<Unity.Entities.Prefab>()
		local6[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		.Dispose()

		if (constant17 == 0)
		    return constant16
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDiffTracking
	static System.Void Bump(System.Collections.Generic.Dictionary`2<T,System.Int32> dictionary, T item)

		if ( == 0)
		endif
        
		  = dictionary.

		System.Collections.Generic.ICollection`1<T> keys = dictionary.Keys
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDiffTracking
	static System.String ArchetypeToString(Unity.Entities.EntityArchetype archetype)
		ulong local2 = 0
		ulong local3 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Text.StringBuilder stringBuilder2 = stringBuilder.Append("{ ") //(String value)
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		while (local3 < )

		    System.Type type = Unity.Entities.TypeManager.GetType()

		    System.String name = type.Name

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.Append(name) //(String value)

		    if (local3 < local2)

		        System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(", ") //(String value)
		    endif
            
		    local3 += 1
		endwhile
        

		System.Text.StringBuilder stringBuilder5 = stringBuilder.Append(" }") //(String value)

		System.String string = stringBuilder.ToString()
		throw new System.MissingMethodException()

		if (local21 != 0)
            goto INSN_1825019C7
        endif
		return string
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1825019C7:



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDiffTracking
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<Unity.Entities.World,ProjectM.EntityDiffTracking/State> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.World,ProjectM.EntityDiffTracking/State>()

		dictionary..ctor()
		. = dictionary


