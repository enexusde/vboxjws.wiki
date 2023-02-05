Examples:

```
import java.io.File;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.FileReader;
import java.io.IOException;
import java.util.Arrays;
import java.util.List;
import java.util.Properties;

import org.virtualbox_7_0.*;

public class TestVirtualboxBasics {
	public VirtualBoxManager manager = VirtualBoxManager.createInstance(null);

	public void testShowMachineList() throws Exception {
		IVirtualBox b = connect();
		List<IMachine> machines = b.getMachines();
		for (IMachine iMachine : machines) {
			System.out.println(iMachine);
		}

	}

	public void testKeyboard() throws Exception {
		IVirtualBox b = connect();
		List<IMachine> machines = b.getMachines();
		for (IMachine m : machines) {
			MachineState d = b.getMachineStates(Arrays.asList(m)).iterator().next();
			if (d == MachineState.Running) {
				ISession s = manager.getSessionObject();
				m.lockMachine(s, LockType.Shared);
				IConsole console = s.getConsole();
				IKeyboard k = console.getKeyboard();
				k.putScancodes(Arrays.asList(25, 25 | 0x80)); // <- sends the character P
				s.unlockMachine();
			}
		}
	}

	public void testScreenshot() throws Exception {
		IVirtualBox b = connect();
		List<IMachine> machines = b.getMachines();
		for (IMachine m : machines) {
			MachineState d = b.getMachineStates(Arrays.asList(m)).iterator().next();
			if (d == MachineState.Running) {
				ISession s = manager.getSessionObject();
				m.lockMachine(s, LockType.Shared);
				IConsole console = s.getConsole();
				IDisplay di = console.getDisplay();
				Holder<Long> h = new Holder<>();
				Holder<Long> w = new Holder<>();
				Holder<Long> bpp = new Holder<>();
				Holder<Integer> xorig = new Holder<>();
				Holder<Integer> yorig = new Holder<>();
				Holder<org.virtualbox_7_0.GuestMonitorStatus> status = new Holder<>();
				di.getScreenResolution(0L, w, h, bpp, xorig, yorig, status);

				byte[] ss = di.takeScreenShotToArray(0L, w.value, h.value, BitmapFormat.PNG);
				File imageFile = File.createTempFile("rmss_", ".png");
				System.out.println(imageFile.getAbsolutePath());
				FileOutputStream fos = new FileOutputStream(imageFile);
				fos.write(ss);
				fos.close();
				s.unlockMachine();
			}
		}
	}

	public void testMoveMouse() throws Exception {
		IVirtualBox b = connect();
		List<IMachine> machines = b.getMachines();
		for (IMachine m : machines) {
			MachineState d = b.getMachineStates(Arrays.asList(m)).iterator().next();
			if (d == MachineState.Running) {
				ISession s = manager.getSessionObject();
				m.lockMachine(s, LockType.Shared);
				IConsole console = s.getConsole();
				console.getMouse().putMouseEvent(5, 5, 0, 0, 0);

			}
		}
	}

	public void testStartFirstMachine() throws Exception {
		IVirtualBox b = connect();
		List<IMachine> machines = b.getMachines();
		List<MachineState> d = b.getMachineStates(machines);
		for (MachineState machineState : d) {
			if (machineState == MachineState.PoweredOff) {
				System.out.println("Machine is off!");

			}
		}
		IMachine first = machines.iterator().next();
		// manager.startVm(first.getId(), "gui", 15_000);
		Thread.currentThread().sleep(15_000);
		ISession s = manager.openMachineSession(first);
		s.getConsole().powerButton();
	}

	private IVirtualBox connect() throws IOException, FileNotFoundException {

		Properties p = new Properties();
		p.load(new FileReader(System.getProperty("user.home") + "/vb.properties"));
		manager.connect("http://localhost:18083", p.getProperty("user"), p.getProperty("pass"));
		IVirtualBox vBox = manager.getVBox();
		return vBox;
	}
}
```