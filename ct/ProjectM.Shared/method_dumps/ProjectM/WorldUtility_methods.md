Type: WorldUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldUtility
	static Unity.Entities.World FindWorld(System.String name, System.Boolean includeInactive)
		. = 18446744073709551614
		ulong local2 = 0
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.World> All = Unity.Entities.World.<All>k__BackingField

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        if (includeInactive == False)
		            local2 += 1
		        else
		            local2 += 1
		        else
		            local2 += 1
		        endif
                

		        .Dispose()

		        if (constant34 != 0)
                    goto INSN_181CFBF45
                endif

		        if (local2 == 0)
                    goto INSN_181CFBF19
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 84)
                    goto INSN_181CFBF19
                endif

		        INSN_181CFBF19:
		        ulong local12 = 0
		        return local12
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_181CFBF45:



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldUtility
	static Unity.Entities.World get_DefaultWorld()

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)
		return world



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldUtility
	static System.Boolean IsServerWorld(Unity.Entities.World world)
		System.String Name = world.<Name>k__BackingField

		System.Boolean boolean = System.String.Equals(Name, "Server") //(String a, String b)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldUtility
	static System.Boolean IsClientWorld(Unity.Entities.World world)
		System.String Name = world.<Name>k__BackingField

		System.Boolean boolean = Name.Contains("Client") //(String value)

		if (boolean == False)
		    return boolean
		endif
        
		System.String Name2 = world.<Name>k__BackingField

		System.Boolean boolean2 = Name2.Contains("Conversion") //(String value)
		System.Boolean local7 = boolean2 == False
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldUtility
	static System.Boolean IsEditorWorld(Unity.Entities.World world)
		System.String Name = world.<Name>k__BackingField

		System.Boolean boolean = System.String.Equals(Name, "Editor World") //(String a, String b)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldUtility
	static System.Boolean IsConversionWorld(Unity.Entities.World world)
		System.String Name = world.<Name>k__BackingField

		System.Boolean boolean = System.String.Equals(Name, "ConversionWorld") //(String a, String b)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldUtility
	static System.Void CleanUpPhysicsGarbage()

		UnityEngine.GameObject gameObject = UnityEngine.GameObject.Find("DebugStream.DrawComponent") //(String name)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, local5) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Object.DestroyImmediate(gameObject) //(Object obj)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldUtility
	static System.Void SetFixedTimestep(Unity.Entities.ComponentSystemGroup system, System.Boolean enabled, System.Single deltaTime)
		ulong local3 = 0

		if (enabled == False)
		    system.<FixedRateManager>k__BackingField = local3
		    return
		endif
        

		Unity.Entities.World world = system.World

		Unity.Core.TimeData time = world.Time

		Unity.Entities.World world2 = system.World

		Unity.Core.TimeData time2 = world2.Time
		System.Int32 frameCount = time2.FrameCount
		Unity.Entities.FixedRateUtils/FixedRateCatchUpManager fixedRateCatchUpManager = new Unity.Entities.FixedRateUtils/FixedRateCatchUpManager()

		fixedRateCatchUpManager..ctor(deltaTime, deltaTime, frameCount) //(Single fixedDeltaTime, Double startTime, Int32 startFrameCount)
		system.<FixedRateManager>k__BackingField = fixedRateCatchUpManager
		throw new System.NullReferenceException()


