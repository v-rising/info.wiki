Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_Entry> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_Entry>()

		.Clear()
		System.Int64 local5 = 2
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.Scripting.Script_Summon_Castle_Location_Tag>()
		local6[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local6[1] = componentType2

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray = .ToComponentDataArray<Unity.Transforms.Translation>()
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		Unity.Entities.Entity owner = game.GetOwner()

		Unity.Transforms.Translation component = game.GetComponent<Unity.Transforms.Translation>()
		  = component.

		game..ctor()
		ulong local19 = 0
		ulong local20 = 0

		game.Add(local20) //(T& value)
		local19 += 1
		local19 += 12
		local19 += 8

		Unity.Collections.NativeSortExtension.Sort<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_Entry>()

		System.Int32 length = game.Length

		if (local19 < length)

		    T item = game.Item
		      = .

		    System.Int32 int32 = game.Add()
		    local19 += 1
		endif
        
		throw new System.MissingMethodException()

		game.Dispose()
		throw new System.MissingMethodException()

		game.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle/Server
	System.Void .ctor()

		base.OnCreateForCompiler()
		return


