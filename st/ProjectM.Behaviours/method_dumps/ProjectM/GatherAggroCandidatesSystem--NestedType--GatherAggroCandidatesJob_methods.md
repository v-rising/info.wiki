Type: GatherAggroCandidatesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.GatherAggroCandidatesSystem/GatherAggroCandidatesJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)

		    System.Boolean isCreated = .IsCreated

		    if (isCreated == False)
		        ulong local8 = 0
		        System.Int32 2 = 2

		        ..ctor(2) //(Allocator allocator)
		        this._CastResults = local8
		    endif
            

		    System.Boolean isCreated2 = .IsCreated

		    if (isCreated2 != False)
                goto INSN_1805F6A0E
            endif
		    ulong local10 = 0
		    System.Int32 4 = 4
		    System.Int32 2 = 2

		    ..ctor(4, 2) //(Int32 initialCapacity, Allocator allocator)
		    this._CachedTeamsChecked = local10

		    INSN_1805F6A0E:
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked
		    this.TeamChecker._TeamsChecked = _CachedTeamsChecked

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		    Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Team> teamType = this.TeamType

		    Unity.Collections.NativeArray`1<ProjectM.Team> nativeArray3 = .GetNativeArray<ProjectM.Team>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.FactionReference> factionReferenceType = this.FactionReferenceType

		    Unity.Collections.NativeArray`1<ProjectM.FactionReference> nativeArray4 = .GetNativeArray<ProjectM.FactionReference>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.AggroConsumer> aggroConsumerType = this.AggroConsumerType

		    Unity.Collections.NativeArray`1<ProjectM.AggroConsumer> nativeArray5 = .GetNativeArray<ProjectM.AggroConsumer>()
		    System.Int32 2 = 2

		    ..ctor()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.ServantData> servantDataType = this.ServantDataType

		    System.Boolean boolean2 = chunk.Has<ProjectM.ServantData>(servantDataType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (boolean2 == False)
                goto INSN_1805F6B26
            endif

		    INSN_1805F6B26:
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Minion> minionType = this.MinionType

		    System.Boolean boolean3 = chunk.Has<ProjectM.Minion>(minionType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.GainAggroByVicinity> gainAggroByVicinityType = this.GainAggroByVicinityType

		    System.Boolean boolean4 = chunk.Has<ProjectM.GainAggroByVicinity>(gainAggroByVicinityType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (boolean4 == False)
                goto INSN_1805F6CF4
            endif
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.GainAggroByVicinity> gainAggroByVicinityType2 = this.GainAggroByVicinityType

		    Unity.Collections.NativeArray`1<ProjectM.GainAggroByVicinity> nativeArray6 = .GetNativeArray<ProjectM.GainAggroByVicinity>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.AggroModifiers> aggroModifiersType = this.AggroModifiersType

		    Unity.Collections.NativeArray`1<ProjectM.AggroModifiers> nativeArray7 = .GetNativeArray<ProjectM.AggroModifiers>()
		    ulong local35 = 0
		    ulong local37 = 0
		      = chunkIndex.

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (constant90 != 0)
                goto INSN_1805F6C81
            endif

		    INSN_1805F6C81:

		    [instruction error - managed method being called is null]
		      =  * .

		    [instruction error - managed method being called is null]

		    if (constant90 != 0)
                goto INSN_1805F6CBB
            endif

		    INSN_1805F6CBB:

		    if (constant94 != 2)
                goto INSN_1805F6CCE
            endif

		    INSN_1805F6CCE:
		    local35 += 1
		    chunkIndex += 20
		    local37.m_value = constant86
		    local37 += 4

		    INSN_1805F6CF4:
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.GainAlertByVicinity> gainAlertByVicinityType = this.GainAlertByVicinityType

		    System.Boolean boolean5 = chunk.Has<ProjectM.GainAlertByVicinity>(gainAlertByVicinityType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (boolean5 == False)
                goto INSN_1805F6E91
            endif
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.GainAlertByVicinity> gainAlertByVicinityType2 = this.GainAlertByVicinityType

		    Unity.Collections.NativeArray`1<ProjectM.GainAlertByVicinity> nativeArray8 = .GetNativeArray<ProjectM.GainAlertByVicinity>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.AlertModifiers> alertModifiersType = this.AlertModifiersType

		    Unity.Collections.NativeArray`1<ProjectM.AlertModifiers> nativeArray9 = .GetNativeArray<ProjectM.AlertModifiers>()
		    ulong local50 = 0
		    ulong local52 = 0
		      = chunkIndex.

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (nativeArray9 != 0)
                goto INSN_1805F6E1C
            endif

		    INSN_1805F6E1C:

		    [instruction error - managed method being called is null]
		      =  * .

		    [instruction error - managed method being called is null]

		    if (constant114 != 0)
                goto INSN_1805F6E58
            endif

		    INSN_1805F6E58:

		    if (constant116 != 2)
                goto INSN_1805F6E6B
            endif

		    INSN_1805F6E6B:
		    local50 += 1
		    chunkIndex += 28
		    local52.m_value = constant86
		    local52 += 4

		    INSN_1805F6E91:
		    Unity.Entities.BufferTypeHandle`1<ProjectM.AggroCandidateBufferElement> aggroCandidateBufferType = this.AggroCandidateBufferType

		    Unity.Entities.BufferAccessor`1<ProjectM.AggroCandidateBufferElement> bufferAccessor = .GetBufferAccessor<ProjectM.AggroCandidateBufferElement>()
		    ulong local60 = 0

		    Unity.Entities.Entity elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Entities.Entity>()

		    Unity.Transforms.Translation elementAsReadonlyRef2 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Transforms.Translation>()

		    ProjectM.FactionReference elementAsReadonlyRef3 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.FactionReference>()

		    ProjectM.AggroConsumer elementAsReadonlyRef4 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.AggroConsumer>()

		    ProjectM.Team elementAsReadonlyRef5 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.Team>()

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		      = elementAsReadonlyRef3.

		    [instruction error - managed method being called is null]
		    Unity.Entities.BufferHeader* local73 = item.m_Buffer

		    ProjectM.Faction item2 = .Item
		      = elementAsReadonlyRef2.

		    System.Boolean boolean6 = .OverlappingCircle()
		    ulong local80 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_1805F7330
            endif

		    T item3 = .Item
		      = .
		      = .
		      = .
		      = .

		    [instruction error - managed method being called is null]

		    if (item3 != 0)
                goto INSN_1805F730E
            endif

		    [instruction error - managed method being called is null]

		    ProjectM.Faction item4 = .Item
		      = elementAsReadonlyRef5.

		    System.Boolean boolean7 = ProjectM.TeamCheckerFunctions`1.HasUnitRelation()

		    if (boolean7 == False)
                goto INSN_1805F730E
            endif

		    if (this.PvpEnabled != False)
                goto INSN_1805F720F
            endif

		    System.Boolean boolean8 = .HasComponent()

		    if (boolean8 != False)
                goto INSN_1805F720F
            endif

		    System.Boolean boolean9 = .HasComponent()

		    if (boolean9 == False)
                goto INSN_1805F730E
            endif

		    INSN_1805F720F:
		      = elementAsReadonlyRef2.
		      = this.
		    ProjectM.Terrain.TerrainChunkLookup terrainChunkLookup = this.TerrainChunkLookup

		    System.Boolean boolean10 = ProjectM.LineOfSightUtility.AiLineOfSight()

		    if (boolean10 == False)
                goto INSN_1805F730E
            endif

		    System.Boolean boolean11 = ProjectM.AggroUtility.TooFarFromPreCombatPosition()

		    if (boolean11 != False)
                goto INSN_1805F730E
            endif

		    System.Int32 int32 = elementAsReadonlyRef4.Add()

		    INSN_1805F730E:
		    local80 += 1

		    System.Int32 length2 = .Length

		    INSN_1805F7330:
		    local60 += 1
		endif
        
		return


