Type: WeakRefTracker_EntityManagement


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker_EntityManagement
	System.Void RemoveBufferWeakRef(ProjectM.Network.NetworkId networkId, ProjectM.Network.WeakRefFieldId fieldId)
		ulong local3 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = this.Remove()
		      = this.

		    Unity.Collections.NativeHashMapExtensions.Remove<ProjectM.Network.NetworkId, ProjectM.Network.WeakRefTracker/WeakRefId>()
		    local3 += 1
		endwhile
        
		goto INSN_181EF3654
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker_EntityManagement
	System.Void RemoveComponentWeakRef(ProjectM.Network.NetworkId networkId, ProjectM.Network.WeakRefFieldId fieldId)
		ulong local3 = 0

		System.Boolean boolean = this.TryRemoveWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker_EntityManagement
	System.Boolean TryRemoveWeakRef(ProjectM.Network.WeakRefTracker/WeakRefId weakRef)

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = this.Remove()
		      = this.

		    Unity.Collections.NativeHashMapExtensions.Remove<ProjectM.Network.NetworkId, ProjectM.Network.WeakRefTracker/WeakRefId>()
		    return True
		endif
        
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker_EntityManagement
	System.Void .ctor(ProjectM.Network.WeakRefTracker weakRefTracker)
		Unity.Collections.NativeMultiHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.WeakRefTracker/WeakRefId> references_ToNetworkId_FromWeakRef = weakRefTracker.References_ToNetworkId_FromWeakRef
		this.WeakRefTracker = constant1
		Unity.Collections.NativeQueue`1<ProjectM.Network.WeakRefTracker/NewEntityEntry> newEntities = weakRefTracker.NewEntities
		this. = references_ToNetworkId_FromWeakRef
		this. = newEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker_EntityManagement
	System.Void CreateEntity(ProjectM.Network.NetworkId networkId, Unity.Entities.Entity entity, ProjectM.Network.NetworkSnapshotType snapshotType)

		.Enqueue()

		this.CreateEntity_Generated(networkId, snapshotType) //(NetworkId networkId, NetworkSnapshotType snapshotType)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker_EntityManagement
	System.Void DestroyEntity(ProjectM.Network.NetworkId networkId, ProjectM.Network.NetworkSnapshotType snapshotType)

		this.DestroyEntity_Generated(networkId, snapshotType) //(NetworkId networkId, NetworkSnapshotType snapshotType)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker_EntityManagement
	System.Void CreateEntity_Generated(ProjectM.Network.NetworkId networkId, ProjectM.Network.NetworkSnapshotType snapshotType)

		if (snapshotType <= 251)
		     += constant5
		    System.Int64 local3 = 1
		    ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local6 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 4
		    ProjectM.Network.NetworkId empty2 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 5
		    ProjectM.Network.NetworkId empty3 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 7
		    ProjectM.Network.NetworkId empty4 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 8 = 8
		    System.Int64 local13 = 10
		    ProjectM.Network.NetworkId empty5 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local16 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 11 = 11
		    System.Int64 local17 = 12
		    ProjectM.Network.NetworkId empty6 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local21 = 13
		    ProjectM.Network.NetworkId empty7 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local24 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 14 = 14
		    System.Int64 local25 = 15
		    ProjectM.Network.NetworkId empty8 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local28 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 16
		    ProjectM.Network.NetworkId empty9 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 17
		    ProjectM.Network.NetworkId empty10 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 19
		    ProjectM.Network.NetworkId empty11 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 20
		    ProjectM.Network.NetworkId empty12 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 21 = 21
		    System.Int64 local37 = 22
		    ProjectM.Network.NetworkId empty13 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local40 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 23
		    ProjectM.Network.NetworkId empty14 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 24
		    ProjectM.Network.NetworkId empty15 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 25 = 25
		    System.Int64 local45 = 26
		    ProjectM.Network.NetworkId empty16 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local48 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 27 = 27
		    System.Int64 local49 = 28
		    ProjectM.Network.NetworkId empty17 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local52 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 29
		    ProjectM.Network.NetworkId empty18 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 30
		    ProjectM.Network.NetworkId empty19 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 32
		    ProjectM.Network.NetworkId empty20 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 33
		    ProjectM.Network.NetworkId empty21 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 34 = 34
		    System.Int64 local61 = 35
		    ProjectM.Network.NetworkId empty22 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local64 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 36
		    ProjectM.Network.NetworkId empty23 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 37 = 37
		    System.Int64 local67 = 38
		    ProjectM.Network.NetworkId empty24 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local71 = 40
		    ProjectM.Network.NetworkId empty25 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local74 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 43
		    ProjectM.Network.NetworkId empty26 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 44
		    ProjectM.Network.NetworkId empty27 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 47 = 47
		    System.Int64 local79 = 48
		    ProjectM.Network.NetworkId empty28 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local82 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 49
		    ProjectM.Network.NetworkId empty29 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 50
		    ProjectM.Network.NetworkId empty30 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 51 = 51
		    System.Int64 local87 = 53
		    ProjectM.Network.NetworkId empty31 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local91 = 54
		    ProjectM.Network.NetworkId empty32 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local94 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 55
		    ProjectM.Network.NetworkId empty33 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 56 = 56
		    System.Int64 local97 = 57
		    ProjectM.Network.NetworkId empty34 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local101 = 59
		    ProjectM.Network.NetworkId empty35 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local104 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 60 = 60
		    System.Int64 local105 = 61
		    ProjectM.Network.NetworkId empty36 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local108 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 62 = 62
		    System.Int64 local109 = 63
		    ProjectM.Network.NetworkId empty37 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local112 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 64 = 64
		    System.Int64 local113 = 65
		    ProjectM.Network.NetworkId empty38 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local116 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 66 = 66
		    System.Int64 local117 = 68
		    ProjectM.Network.NetworkId empty39 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local121 = 69
		    ProjectM.Network.NetworkId empty40 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local124 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 70 = 70
		    System.Int64 local125 = 72
		    ProjectM.Network.NetworkId empty41 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local129 = 73
		    ProjectM.Network.NetworkId empty42 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local133 = 75
		    ProjectM.Network.NetworkId empty43 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local136 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 76
		    ProjectM.Network.NetworkId empty44 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 77 = 77
		    System.Int64 local139 = 78
		    ProjectM.Network.NetworkId empty45 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local142 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 79
		    ProjectM.Network.NetworkId empty46 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 80
		    ProjectM.Network.NetworkId empty47 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 81 = 81
		    System.Int64 local147 = 82
		    ProjectM.Network.NetworkId empty48 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local150 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 85
		    ProjectM.Network.NetworkId empty49 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 86
		    ProjectM.Network.NetworkId empty50 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 88 = 88
		    System.Int64 local155 = 89
		    ProjectM.Network.NetworkId empty51 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local159 = 90
		    ProjectM.Network.NetworkId empty52 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local162 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 92
		    ProjectM.Network.NetworkId empty53 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 93
		    ProjectM.Network.NetworkId empty54 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 94 = 94
		    System.Int64 local167 = 95
		    ProjectM.Network.NetworkId empty55 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local171 = 96
		    ProjectM.Network.NetworkId empty56 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local175 = 97
		    ProjectM.Network.NetworkId empty57 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local178 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 98
		    ProjectM.Network.NetworkId empty58 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 99 = 99
		    System.Int64 local181 = 100
		    ProjectM.Network.NetworkId empty59 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local185 = 101
		    ProjectM.Network.NetworkId empty60 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local188 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 102 = 102
		    System.Int64 local189 = 103
		    ProjectM.Network.NetworkId empty61 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local193 = 104
		    ProjectM.Network.NetworkId empty62 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local196 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 106
		    ProjectM.Network.NetworkId empty63 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 107
		    ProjectM.Network.NetworkId empty64 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 108 = 108
		    System.Int64 local201 = 109
		    ProjectM.Network.NetworkId empty65 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local204 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 112
		    ProjectM.Network.NetworkId empty66 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 0 = 113
		    ProjectM.Network.NetworkId empty67 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 114 = 114
		    System.Int64 local209 = 116
		    ProjectM.Network.NetworkId empty68 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local213 = 117
		    ProjectM.Network.NetworkId empty69 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    System.Int64 local217 = 118
		    ProjectM.Network.NetworkId empty70 = ProjectM.Network.NetworkId.Empty

		    [instruction error - managed method being called is null]
		    ulong local220 = 0

		    this.AddOrUpdateComponentWeakRef()
		    System.Int32 119 = 119



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker_EntityManagement
	System.Void DestroyEntity_Generated(ProjectM.Network.NetworkId networkId, ProjectM.Network.NetworkSnapshotType snapshotType)

		if (snapshotType <= 251)
		    networkId += constant2
		    System.Int64 local3 = 1

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local6 = 4

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local9 = 5

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local12 = 7

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local15 = 8

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local18 = 2

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local21 = 3

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local24 = 6

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    return
		    System.Int64 local27 = 10

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local30 = 11

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local35 = 13

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local39 = 15

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local42 = 16

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local45 = 17

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local48 = 19

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local51 = 20

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local54 = 21

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local58 = 22

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local61 = 23

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local64 = 24

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local68 = 26

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local72 = 28

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local75 = 29

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local78 = 30

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local81 = 32

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local84 = 33

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local87 = 34

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local91 = 35

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local94 = 36

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local100 = 40

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local103 = 43

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local106 = 44

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local109 = 47

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local112 = 41

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local115 = 42

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local118 = 45

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local122 = 48

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local125 = 49

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local128 = 50

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local132 = 53

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local136 = 54

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local139 = 55

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local144 = 59

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local147 = 60

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local151 = 61

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local155 = 63

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local159 = 65

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local165 = 69

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local169 = 72

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local174 = 75

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local177 = 76

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local180 = 77

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local184 = 78

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local187 = 79

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local190 = 80

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local194 = 82

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local197 = 85

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local200 = 86

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local203 = 88

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local206 = 83

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local209 = 84

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local214 = 90

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local217 = 92

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local220 = 93

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local223 = 94

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local229 = 97

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local232 = 98

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local237 = 101

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local242 = 104

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local245 = 106

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local248 = 107

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local251 = 108

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local255 = 109

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local258 = 112

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local261 = 113

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local264 = 114

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local267 = 110

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local274 = 118

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local278 = 120

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local282 = 122

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local285 = 123

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local288 = 124

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local291 = 126

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local294 = 127

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local297 = 128

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local300 = 130

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local303 = 125

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local307 = 133

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local310 = 134

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local313 = 136

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local316 = 131

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local319 = 132

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local323 = 137

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local326 = 138

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local330 = 140

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local334 = 142

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local338 = 144

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local341 = 146

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local344 = 147

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local347 = 148

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local350 = 150

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local353 = 152

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local356 = 145

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local359 = 149

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local362 = 151

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local366 = 154

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local369 = 155

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local372 = 156

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local375 = 158

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local378 = 159

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local381 = 160

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local386 = 162

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local389 = 163

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local392 = 164

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local395 = 166

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local398 = 167

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local401 = 168

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local405 = 169

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local408 = 171

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local411 = 172

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local414 = 173

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local419 = 175

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local422 = 178

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local425 = 179

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local428 = 180

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local431 = 176

		    [instruction error - managed method being called is null]

		    this.RemoveBufferWeakRef()
		    System.Int64 local435 = 181

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local440 = 184

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local444 = 186

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local447 = 187

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local450 = 188

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local453 = 190

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local456 = 191

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local459 = 192

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local463 = 193

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local466 = 194

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local469 = 195

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local472 = 197

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local475 = 198

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local478 = 199

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local483 = 201

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local486 = 202

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()
		    System.Int64 local491 = 205

		    [instruction error - managed method being called is null]

		    this.RemoveComponentWeakRef()


