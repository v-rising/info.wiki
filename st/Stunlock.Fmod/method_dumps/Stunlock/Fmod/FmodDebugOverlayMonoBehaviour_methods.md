Type: FmodDebugOverlayMonoBehaviour


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodDebugOverlayMonoBehaviour
	System.Void OnGUI()
		Stunlock.Fmod.StudioManager studioManager = this.StudioManager

		if (studioManager != 0)

		    System.Boolean isValid = .isValid()

		    if (isValid != False)

		        System.Int32 instanceID = base.GetInstanceID()
		        UnityEngine.Rect windowRect = this.windowRect
		        UnityEngine.GUI/WindowFunction windowFunction = new UnityEngine.GUI/WindowFunction()

		        windowFunction..ctor(this, {'DrawDebugOverlay' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        UnityEngine.Rect rect = UnityEngine.GUI.Window()
		        this.windowRect = constant23
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodDebugOverlayMonoBehaviour
	System.Void DrawDebugOverlay(System.Int32 windowID)
		System.Single lastDebugUpdate = this.lastDebugUpdate
		ulong local4 = 0
		ulong local5 = 0

		System.Single unscaledTime = UnityEngine.Time.unscaledTime

		if (unscaledTime > lastDebugUpdate)
		    Stunlock.Fmod.StudioManager studioManager = this.StudioManager
		    FMOD.DSP mixerHead = this.mixerHead

		    [instruction error - managed method being called is null]

		    if (IntPtr == 0)
		        ulong local21 = 0

		        FMOD.RESULT rESULT = .setMeteringEnabled(local21, True) //(Boolean inputEnabled, Boolean outputEnabled)
		    endif
            
		    System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()
		    ulong local24 = 0

		    stringBuilder..ctor()

		    FMOD.RESULT cPUUsage = stringBuilder.getCPUUsage(local24) //(CPU_USAGE& usage)

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendFormat("CPU: dsp = {0:F1}%, studio = {1:F1}%
            ", cPUUsage, cPUUsage) //(String format, Object arg0, Object arg1)

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendFormat()

		    System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendFormat("CHANNELS: real = {0}, total = {1}
            ", local43, local44) //(String format, Object arg0, Object arg1)

		    FMOD.RESULT meteringInfo = .getMeteringInfo()
		    ulong local48 = 0
		    ulong local49 = 0

		    if (local43 <= 0)
                goto INSN_1815D9A2E
            endif
		    local4 += 1
		endwhile
        
		goto INSN_1815D9BA0
        

		if (local49 <= local48)
            goto INSN_1815D9A6B
        endif
		System.Single local50 = local49 * 20

		INSN_1815D9A6B:

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendFormat("VOLUME: RMS = {0:f2}db
        ", local51) //(String format, Object arg0)

		System.String string = stringBuilder.ToString()
		this.lastDebugText = string
		ulong local55 = 0

		System.Single unscaledTime2 = UnityEngine.Time.unscaledTime
		this.lastDebugUpdate = unscaledTime2
		endif
    
		ulong local57 = 0

		[instruction error - managed method being called is null]

		UnityEngine.GUI.Label()
		ulong local61 = 0

		UnityEngine.GUI.DragWindow()
		return

		INSN_1815D9BA0:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FmodDebugOverlayMonoBehaviour
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		this.windowRect = local1

		base..ctor()
		return


