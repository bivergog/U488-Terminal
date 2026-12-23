Uterminal 1.3 — Features and quick start

Choose English or Русский in the startup window. Uterminal remembers your choice in settings.ini. Windows regional settings still control the decimal separator on screen.

1. Interfaces
• Use GPIB (IEEE-488), RS-232 or both at once.
• Connect via NI USB-GPIB-HS, AR488 or Prologix. Select GPIB for AR488 and Prologix even though they use COM ports.
• Connect ASCII instruments directly via a serial port or USB-to-RS-232 adapter.
• Discover GPIB listeners and refresh the list of Windows COM ports.
• Add multiple instruments. Assign each serial connection a separate port.

2. Included profiles
• GPIB — V7-53, Advantest R6871E and IEEE 488.2.
• RS-232 — V7-65/5.
• Both interfaces — generic SCPI and an emulator.
• To try the program without hardware, connect the emulator and send READ? with response reading enabled.

3. Profiles and commands
• Create or edit profiles and custom communication standards without rebuilding the program.
• Choose supported interfaces, measurement modes, ranges, setup commands and poll commands.
• Add quick buttons and command descriptions for each instrument.
• Profile files are UTF-8 text files in the Профили folder. Keep the original folder name.
• Each logger entry follows logger=Mode|Range|Setup|Poll. Example for an SCPI meter
  logger=DC voltage, V|Auto|CONF:VOLT:DC|READ?
• Use label=code|description, button=code|caption and ports=gpib, rs232 or both.
• Use live=true for compatible instruments that stream numeric ASCII lines ending in CR or LF.

4. Terminal
• Send commands, read replies, send without waiting or read without sending a command.
• Poll a single instrument or poll instruments in turn. Set the interval and timeout.
• Inspect timestamps, ASCII and hexadecimal data, latency, throughput and error counters.
• Clear counters independently of the connection.

5. GPIB
• Inspect bus lines where supported. Control ATN and REN, send IFC, configure EOI and return to local control with GTL.
• Read the status byte using serial poll, inspect SRQ and check IEEE 488.2 support.
• IFC interrupts transfers on the entire bus.

6. RS-232
• Set baud rate, data bits, parity, stop bits, flow control, DTR and RTS. Settings are saved per profile.
• Choose a transmit terminator (profile default, LF, CR, CRLF or none), reply termination and per-character echo checking.
• Monitor RX and TX activity and byte counts. These indicators reflect driver activity, not pin voltages.
• For the V7-65/5, enable periodic output (ТПД) on the meter. Match its serial settings. Use Live readings to monitor the stream.
• To record, choose Logging → Record selected. Select the matching mode and range as labels. Recording is passive. The terminal sends no setup or poll command and blocks manual transmission during recording.
• Each complete numeric reading produces one record, even when consecutive values match. Pauses produce no extra points. Timestamps reflect processing time on the computer.

7. Logging and files
• Record one or all connected instruments on an interface. Select the measurement, unit and range for each instrument.
• For polled devices, set the interval from 50 to 60,000 ms. Each tick serves the next instrument. Setup commands run before recording when configured.
• Set a duration up to seven days or choose zero for manual stop.
• Save numbered measurements, local timestamps, elapsed time, instrument names, readings, raw replies and errors in CSV and Excel XLSX files.
• Reopen English or Russian Uterminal files to restore charts. Save a separate XLSX copy to keep marker changes. CSV files do not contain markers.

8. Charts and analysis
• Follow measurements in real time. View time and measurement axes with units.
• Click Zoom and drag to select an area. Press Esc to exit zoom mode or reset the view.
• Right-click to mark a point. Use Ctrl + right-click to mark the raw trace while a filter is active.
• Compare raw and filtered traces. Choose median, moving average or exponential smoothing and adjust the window.
• Display the trend and drift in ppm or ppb with automatic or manual scale selection.
• Review mean, minimum, maximum, peak-to-peak range, amplitude and trend on the Excel summary sheet.

9. Combined view
• View both active readings, connection status, a device table and a shared event log.
• Click a meter panel to open the corresponding interface tab.
• Each interface has independent polling, recording and charts.
