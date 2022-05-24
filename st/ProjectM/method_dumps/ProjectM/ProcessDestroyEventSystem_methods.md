Type: ProcessDestroyEventSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ProcessDestroyEventSystem
	System.Void PrintState()
		this._PrintState = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProcessDestroyEventSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyTagEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._EventQuery = constant12
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProcessDestroyEventSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.DestroyTagEvent> nativeArray = .ToComponentDataArray<ProjectM.DestroyTagEvent>()

		if (this._PrintState == local2)

		    if (this.LogDestroys != local2)
		    endif
            
		    System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		    stringBuilder..ctor()

		    Unity.Entities.World world = base.World

		    System.String string = System.String.Format()

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)

		    while (local2 < )
		        System.Int32 0 = 0
		        ulong local16 = 0

		        if (this._PrintState == local16)

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		            System.String string2 = System.String.Format("    {0} DestroyReason: {1} DestroyDebugReason: {2}", debugName, debugName, debugName) //(String format, Object arg0, Object arg1, Object arg2)

		            System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string2) //(String value)
		            local2 += 1
		        endwhile
                
		        goto INSN_184822294
                

		        System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine()

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName()

		        System.String string3 = System.String.Format("{0} DestroyReason: {1} DestroyDebugReason: {2}", debugName2, debugName2, debugName2) //(String format, Object arg0, Object arg1, Object arg2)

		        System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string3) //(String value)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.String archetypeSizeAnalysisInfo = ProjectM.DOTSAnalyzer.GetArchetypeSizeAnalysisInfo()

		        System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(archetypeSizeAnalysisInfo) //(String value)
		        local2 += 1

		        INSN_184822294:

		        System.String string4 = stringBuilder.ToString()

		        UnityEngine.Debug.Log(string4) //(Object message)
		        this._PrintState = False
		    endif
            

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		    Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		    .DestroyEntity(_EventQuery) //(EntityQuery entityQuery)

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_18482262F
            endif

		    T current = .Current
		      = .

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.VampireTag>()

		    if (boolean2 != False)
                goto INSN_1848224C2
            endif

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<Unity.Entities.SpawnTag>()

		    if (boolean3 != False)
                goto INSN_18482249A
            endif

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    System.Boolean boolean4 = .Exists()

		    if (boolean4 == False)
                goto INSN_184822340
            endif

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    System.Boolean boolean5 = .AddComponent<Unity.Entities.DestroyTag>()

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		    System.Boolean boolean6 = .HasComponent<ProjectM.DestroyData>()

		    if (boolean6 == False)
                goto INSN_184822340
            endif

		    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		    .SetComponentData<ProjectM.DestroyData>()

		    INSN_18482249A:

		    Unity.Entities.EntityManager entityManager11 = .EntityManager

		    ProjectM.Shared.DestroyUtility.DestroyWithReason()

		    INSN_1848224C2:
		    System.Object[] local69 = new System.Object[4]
		    local69[0] = constant88
		    local69[1] = constant88
		    local69[2] = constant98
		    local69[3] = constant98

		    System.String string5 = System.String.Format("Vampire with Entity ID: {0}:{1} was tagged as destroy for some reason! Destroy is declined if in live! DestroyReason: {2} DestroyDebugReason: {3}", local69) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string5) //(Object message)

		    INSN_18482262F:
		    local2 += 1

		    .Dispose()

		    if (local72 != 0)
                goto INSN_1848226F8
            endif

		    if (local2 == 0)
                goto INSN_184822682
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 663)
                goto INSN_184822682
            endif

		    INSN_184822682:
		    throw new System.MissingMethodException()

		    if (local72 != 0)
                goto INSN_18482270D
            endif
		    return
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()

		    INSN_1848226F8:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18482270D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ProcessDestroyEventSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProcessDestroyEventSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


