Type: <>c__DisplayClass_SerializeHeader


	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_SerializeHeader
	System.Void OriginalLambdaBody()
		ulong local1 = 0

		System.Int32 value = .Value

		..ctor()
		System.Int32 revision = this.gameVersion.Revision
		ProjectM.PersistenceVersion currentPersistenceVersion = this.currentPersistenceVersion
		ProjectM.ApplicationType applicationType = this.applicationType
		ProjectM.PrefabConversionMethod conversionMethod = this.conversionMethod

		ProjectM.PersistenceHeaderMetadata.Serialize()

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays()

		System.Int32 length = .Length

		[instruction error - managed method being called is null]
		ulong local17 = 0

		System.Int32 length2 = .Length

		if (length2 > 0)

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local22 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (length2 != 0)

		        System.String string = System.String.Format("Serialize Entity {0} - Entity= Entity.Null", length2) //(String format, Object arg0)

		        UnityEngine.Debug.Log(string) //(Object message)
		    endif
            

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_181BFAC62
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Int32 length3 = .Length

		    [instruction error - managed method being called is null]

		    System.Int32 length4 = .Length

		    if (length4 <= 0)
                goto INSN_181BFAC71
            endif

		    Unity.Entities.LinkedEntityGroup item2 = .Item
		    Unity.Entities.Entity local35 = item2.Value

		    [instruction error - managed method being called is null]
		    Unity.Entities.Entity local36 = item2.Value

		    [instruction error - managed method being called is null]
		    local17 += 1

		    System.Int32 length5 = .Length

		    INSN_181BFAC62:

		    [instruction error - managed method being called is null]

		    INSN_181BFAC71:
		    local17 += 1
		    local17 += 4
		    local17 += 8

		    System.Int32 length6 = .Length
		endif
        

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		if (length7 <= 0)
            goto INSN_181BFAD62
        endif

		[instruction error - managed method being called is null]

		if (length7 != 0)
            goto INSN_181BFAD51
        endif
		local17 += 1

		Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local17) //(Int32 typeIndex)
		System.UInt64 stableTypeHash = typeInfo.StableTypeHash

		.Serialize(local1) //(NetBufferOut& writer)

		INSN_181BFAD51:
		local17 += 1

		System.Int32 length8 = .Length

		INSN_181BFAD62:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.Int32 length9 = this.Length

		if (length9 <= 0)
            goto INSN_181BFAF18
        endif

		[instruction error - managed method being called is null]

		if (length9 != 0)
            goto INSN_181BFAF04
        endif
		local17 += 1

		Unity.Entities.TypeManager/TypeInfo typeInfo2 = Unity.Entities.TypeManager.GetTypeInfo(local17) //(Int32 typeIndex)

		System.Type type = typeInfo2.Type

		if (type == 0)
            goto INSN_181BFAE35
        endif

		System.String fullName = type.FullName

		if (fullName != 0)
            goto INSN_181BFAE68
        endif

		INSN_181BFAE35:
		System.UInt64 stableTypeHash2 = typeInfo2.StableTypeHash

		System.String string2 = System.String.Format("UNKNOWN_{0}", stableTypeHash2) //(String format, Object arg0)

		INSN_181BFAE68:

		..ctor(string2) //(String source)
		  = string2.
		  = string2.
		  = string2.
		  = string2.
		  = string2.
		  = string2.

		if (fullName != 0)
            goto INSN_181BFAEA0
        endif

		.Serialize(local1) //(NetBufferOut& writer)

		INSN_181BFAF04:
		local17 += 1

		System.Int32 length10 = this.Length

		INSN_181BFAF18:

		[instruction error - managed method being called is null]

		this.Value = local1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_SerializeHeader
	System.Void ReadFromDisplayClass(ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass38_0& displayClass)
		System.Int32 revision = displayClass.gameVersion.Revision
		  = displayClass.
		this.netBufferData = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.gameVersion.Revision = revision
		ProjectM.PersistenceVersion currentPersistenceVersion = displayClass.currentPersistenceVersion
		this.prefabLookupMap = prefabLookupMap
		this.currentPersistenceVersion = currentPersistenceVersion
		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> getLinkedEntityGroup = displayClass.getLinkedEntityGroup
		ProjectM.ApplicationType applicationType = displayClass.applicationType
		this. = 
		this.applicationType = applicationType
		  = displayClass.
		ProjectM.PrefabConversionMethod conversionMethod = displayClass.conversionMethod
		this.getLinkedEntityGroup = getLinkedEntityGroup
		this.conversionMethod = conversionMethod
		this. = 
		Unity.Collections.NativeBitArray excludeComponentTypes = displayClass.excludeComponentTypes
		this.excludeComponentTypes = excludeComponentTypes
		Unity.Collections.NativeBitArray removeComponentFromArchetype = displayClass.removeComponentFromArchetype
		this.removeComponentFromArchetype = removeComponentFromArchetype
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_SerializeHeader
	System.Void WriteToDisplayClass(ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass38_0& displayClass)
		System.Int32 revision = this.gameVersion.Revision
		  = this.
		displayClass.netBufferData = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.gameVersion.Revision = revision
		ProjectM.PersistenceVersion currentPersistenceVersion = this.currentPersistenceVersion
		displayClass.prefabLookupMap = prefabLookupMap
		displayClass.currentPersistenceVersion = currentPersistenceVersion
		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> getLinkedEntityGroup = this.getLinkedEntityGroup
		ProjectM.ApplicationType applicationType = this.applicationType
		displayClass. = 
		displayClass.applicationType = applicationType
		  = this.
		ProjectM.PrefabConversionMethod conversionMethod = this.conversionMethod
		displayClass.getLinkedEntityGroup = getLinkedEntityGroup
		displayClass.conversionMethod = conversionMethod
		displayClass. = 
		Unity.Collections.NativeBitArray excludeComponentTypes = this.excludeComponentTypes
		displayClass.excludeComponentTypes = excludeComponentTypes
		Unity.Collections.NativeBitArray removeComponentFromArchetype = this.removeComponentFromArchetype
		displayClass.removeComponentFromArchetype = removeComponentFromArchetype
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_SerializeHeader
	System.Void Execute()

		this.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_SerializeHeader
	System.Void ScheduleTimeInitialize(ProjectM.SerializePersistenceSystemV2 componentSystem, ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass38_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass38_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_SerializeHeader
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		jobData.Execute()
		return


