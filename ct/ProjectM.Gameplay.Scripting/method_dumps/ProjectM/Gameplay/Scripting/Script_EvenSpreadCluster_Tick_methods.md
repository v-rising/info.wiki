Type: Script_EvenSpreadCluster_Tick


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster_Tick
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Throw_Prefabs_To_Spawn> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.Throw_Prefabs_To_Spawn>()
		ulong local6 = 0
		ulong local7 = 0
		System.Collections.Generic.List`1<ProjectM.PrefabGuidComponent> initialEntries = this.InitialEntries
		System.Int32 32 = 32

		while (local7 < )
		    ulong local10 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = initialEntries._items
		     local12 = _items[]

		    System.Int32 count = local12.Count

		    System.Int32 int32 = .Add(count) //(T elem)
		    System.Collections.Generic.List`1<ProjectM.PrefabGuidComponent> initialEntries2 = this.InitialEntries
		    local6 += 1
		     += 8
		    local7 = local6
		endwhile
        
		System.Int32 count2 = this.Count
		System.Single offsetAngle = this.OffsetAngle
		System.Boolean individualRandom = this.IndividualRandom
		System.Boolean useAimDirection = this.UseAimDirection
		System.Boolean useAIReturnPosAsOrigo = this.UseAIReturnPosAsOrigo
		System.Boolean alwaysMaxRange = this.AlwaysMaxRange
		offsetAngle = local19
		offsetAngle = local20

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.EvenSpreadCluster_Tick_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster_Tick
	System.Void .ctor()
		this.Count = 4
		this.UseAimDirection = True

		base..ctor()
		return


