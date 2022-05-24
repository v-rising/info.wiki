Type: VxUnityInterop


	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop
	static VivoxUnity.VxUnityInterop get_Instance()
		ulong local1 = 0
		System.Object m_Lock = VivoxUnity.VxUnityInterop.m_Lock

		System.Threading.Monitor.Enter(m_Lock, local1) //(Object obj, Boolean& lockTaken)
		VivoxUnity.VxUnityInterop m_Instance = VivoxUnity.VxUnityInterop.m_Instance
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(m_Instance, local6) //(Object x, Object y)

		if (boolean != False)

		    VivoxUnity.VxUnityInterop vxUnityInterop = UnityEngine.Object.FindObjectOfType<VivoxUnity.VxUnityInterop>()
		     += 8
		    VivoxUnity.VxUnityInterop.m_Lock = vxUnityInterop
		    ulong local10 = 0
		    VivoxUnity.VxUnityInterop m_Instance2 = VivoxUnity.VxUnityInterop.m_Instance

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(m_Instance2, local10) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		        gameObject..ctor()

		        VivoxUnity.VxUnityInterop vxUnityInterop2 = gameObject.AddComponent<VivoxUnity.VxUnityInterop>()
		         += 8
		        VivoxUnity.VxUnityInterop.m_Lock = vxUnityInterop2

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'VxUnityInterop' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.String string = typeFromHandle.ToString()

		        System.String string2 = System.String.Concat(string, " (Singleton)") //(String str0, String str1)

		        gameObject.name = string2
		    endif
            
		    VivoxUnity.VxUnityInterop m_Instance3 = VivoxUnity.VxUnityInterop.m_Instance

		    UnityEngine.GameObject gameObject2 = m_Instance3.gameObject

		    UnityEngine.Object.DontDestroyOnLoad(gameObject2) //(Object target)
		    VivoxUnity.VxUnityInterop m_Instance4 = VivoxUnity.VxUnityInterop.m_Instance

		    if ( == 0)
                goto INSN_1834B0672
            endif

		    System.Threading.Monitor.Exit(m_Lock) //(Object obj)

		    INSN_1834B0672:

		    if (constant82 != 0)
                goto INSN_1834B0699
            endif
		    return m_Instance4
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1834B0699:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop
	System.Void OnApplicationQuit()
		this.quitting = True
		ulong local1 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		instance.Cleanup()
		ulong local4 = 0

		System.Int32 int32 = VivoxCoreInstance.Uninitialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop
	System.Void StartVivoxUnity()
		VivoxUnity.VxUnityInterop/<VivoxUnityRun>d__7 enumeratorInstance = new VivoxUnity.VxUnityInterop/<VivoxUnityRun>d__7()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)

		UnityEngine.Coroutine coroutine = base.StartCoroutine(enumeratorInstance) //(IEnumerator routine)
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop
	System.Collections.IEnumerator VivoxUnityRun()
		VivoxUnity.VxUnityInterop/<VivoxUnityRun>d__7 enumeratorInstance = new VivoxUnity.VxUnityInterop/<VivoxUnityRun>d__7()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		return enumeratorInstance



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop
	System.Void OnDestroy()

		System.Type type = base.GetType()
		System.String[] local3 = new System.String[9]

		System.String namespace = type.Namespace

		if (namespace != 0)

		    if (namespace == 0)
                goto INSN_1834B00E0
            endif
		endif
        
		local3[0] = namespace

		if (" requrires " == 0)
            goto INSN_1834AFE80
        endif

		if (" requrires " == 0)
            goto INSN_1834B0100
        endif

		INSN_1834AFE80:
		local3[1] = " requrires "

		System.String name = type.Name

		if (name == 0)
            goto INSN_1834AFECC
        endif

		if (name == 0)
            goto INSN_1834B0120
        endif

		INSN_1834AFECC:
		local3[2] = name

		if (" to communicate messages to and from " == 0)
            goto INSN_1834AFF10
        endif

		if (" to communicate messages to and from " == 0)
            goto INSN_1834B0140
        endif

		INSN_1834AFF10:
		local3[3] = " to communicate messages to and from "

		System.String namespace2 = type.Namespace

		if (namespace2 == 0)
            goto INSN_1834AFF5C
        endif

		if (namespace2 == 0)
            goto INSN_1834B0160
        endif

		INSN_1834AFF5C:
		local3[4] = namespace2

		if (" Core. Deleting this object will prevent the " == 0)
            goto INSN_1834AFFA0
        endif

		if (" Core. Deleting this object will prevent the " == 0)
            goto INSN_1834B0180
        endif

		INSN_1834AFFA0:
		local3[5] = " Core. Deleting this object will prevent the "

		System.String namespace3 = type.Namespace

		if (namespace3 == 0)
            goto INSN_1834AFFEC
        endif

		if (namespace3 == 0)
            goto INSN_1834B01A0
        endif

		INSN_1834AFFEC:
		local3[6] = namespace3

		if (" SDK from working.  If you would like to change it's implementation please override StartVivoxUnity method in " == 0)
            goto INSN_1834B0030
        endif

		if (" SDK from working.  If you would like to change it's implementation please override StartVivoxUnity method in " == 0)
            goto INSN_1834B01C0
        endif

		INSN_1834B0030:
		local3[7] = " SDK from working.  If you would like to change it's implementation please override StartVivoxUnity method in "

		System.String name2 = type.Name

		if (name2 == 0)
            goto INSN_1834B007C
        endif

		if (name2 == 0)
            goto INSN_1834B01E0
        endif

		INSN_1834B007C:
		local3[8] = name2

		System.String string = System.String.Concat(local3) //(String[] values)

		UnityEngine.Debug.LogWarning(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_1834B00E0:

		INSN_1834B0100:

		INSN_1834B0120:

		INSN_1834B0140:

		INSN_1834B0160:

		INSN_1834B0180:

		INSN_1834B01A0:

		INSN_1834B01C0:

		INSN_1834B01E0:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop
	static System.Void .cctor()
		System.Object object = new System.Object()

		object..ctor()
		VivoxUnity.VxUnityInterop.m_Lock = object


