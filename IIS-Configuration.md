- My advice would be to create a dedicated app pool for the application

This app needs to be always runing even after a server reboot. To ensure tha app will start completely without any connection to the UI, follow these instructions:

- Set version of CLR.NET to V4.0
- Starting mode : Always running
- Recycle : Time span to 0 minute
