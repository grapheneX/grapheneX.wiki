<table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">Name</th>
<th title="Field #2">Description</th>
<th title="Field #3">OS Command</th>
<th title="Field #4">Target OS</th>
</tr></thead>
<tbody><tr>
<td>firewall/Disable_File_Sharing</td>
<td>Disable File and Printer Sharing.</td>
<td>netsh advfirewall firewall set rule group=&quot;File and Printer Sharing&quot; new enable=No</td>
<td>Windows</td>
</tr>
<tr>
<td>firewall/Disable_RDP</td>
<td>Disable Remote Desktop Protocol</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server&quot; /v fDenyTSConnections /t REG_DWORD /d 1 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>firewall/RDP_Max_Security</td>
<td>Maximizes the security of a Remote Desktop Connection</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp&quot; /v MinEncryptionLevel /t REG_DWORD /d 4 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>firewall/Enable_Firewall</td>
<td>Enable firewall on all profiles</td>
<td>netsh advfirewall set allprofiles state on</td>
<td>Windows</td>
</tr>
<tr>
<td>firewall/Remove_Enable_LMhosts</td>
<td>Remove Enable LMhosts lookup</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Services\NetBT\Parameters\EnableLMHosts&quot; /v MinEncryptionLevel /t REG_DWORD /d 0 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>firewall/Block_All_Ports</td>
<td>Block all incoming connections</td>
<td>netsh advfirewall set allprofiles firewallpolicy blockinboundalways,allowoutbound</td>
<td>Windows</td>
</tr>
<tr>
<td>firewall/Disable_ICMP_IPV4</td>
<td>Disable the ICMP (IPV4) requests</td>
<td>netsh advfirewall firewall add rule name=&#39;ICMP Allow incoming V4 echo request&#39; protocol=icmpv4:8,any dir=in action=allow</td>
<td>Windows</td>
</tr>
<tr>
<td>firewall/Disable_ICMP_IPV6</td>
<td>Disable the ICMP (IPV6) requests</td>
<td>netsh advfirewall firewall add rule name=&#39;ICMP Allow incoming V6 echo request&#39; protocol=icmpv6:8,any dir=in action=allow</td>
<td>Windows</td>
</tr>
<tr>
<td>firewall/Disable_Sending_Pass_SMB</td>
<td>Some non-Microsoft SMB servers only support unencrypted (plain text) password authentication. Disable sending plain text passwords across the network, when authenticating to an SMB server, for increasing the overall security of the environment</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Services\NetBT\Parameters&quot; /v EnablePlainTextPassword /t REG_DWORD /d 0 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>firewall/Restrict_Shares_Access</td>
<td>Network shares that can be accessed anonymously will not be allowed</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters&quot; /v NullSessionShares /t REG_SZ /d (Blank) /f</td>
<td>Windows</td>
</tr>
<tr>
<td>firewall/Allow_Only_LMA</td>
<td>The Kerberos v5 authentication protocol is the default for authentication for domains. NTLM which is less secure, is retained in later Windows versions for compatibility with standalone systems as well as applications that may still use it. Earlier versions of the LM/NTLM protocol are particularly vulnerable to attack and must be prevented.</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Control\Lsa&quot; /v LmCompatibilityLevel /t REG_DWORD /d 5 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>user/Disable_NULL_Session</td>
<td>Disable NTLM sessions that are allowed to fall back to Null (unauthenticated) sessions for preventing unauthorized access</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Control\Lsa\MSV1_0&quot; /v allownullsessionfallback /t REG_DWORD /d 0 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>user/Disable_The_Guest_Account</td>
<td>Disable the guest accounts for preventing temporary login on a Windows system without requiring to provide credentials/password</td>
<td>net user guest /active:no</td>
<td>Windows</td>
</tr>
<tr>
<td>user/Restrict_Permission_Anon_User</td>
<td>Restrict the permissions of anonymous users</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Control\Lsa&quot; /v EveryoneIncludesAnonymous /t REG_DWORD /d 0 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>user/Require_Keys_For_Login</td>
<td>Enable the Ctrl+Alt+Del keys to login</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System&quot; /v DisableCAD  /t REG_DWORD /d 0 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>user/Disallow_Anon_Enum_Of_SAM</td>
<td>Disallow anonymous logon users (null session connections) to list all account names and enumerate all shared resources</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem&quot; /v NtfsDisableLastAccessUpdate  /t REG_DWORD /d 1 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>user/Prevent_Anon_SAM_Accounts</td>
<td>Disallow anonymous logon users (null session connections) to list all account names for preventing a list of potential points to attack the system.</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa&quot; /v RestrictAnonymousSAM  /t REG_DWORD /d 1 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>user/Prevent_Group_Policy_Refresh</td>
<td>Set Group Policy settings not to be refreshed while a user is currently logged on</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\system&quot; /v DisableBkGndGroupPolicy  /t REG_DWORD /d 0 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>user/Config_Classic_Security_Model</td>
<td>Protect the local accounts with the classic model</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Lsa&quot; /v ForceGuest  /t REG_DWORD /d 0 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>user/Auto_Logout</td>
<td>Set auto logout inactive users</td>
<td>echo &quot;readonly TMOUT=900&quot; &gt;&gt; /etc/profile.d/idle-users.sh; echo &quot;readonly HISTFILE&quot; &gt;&gt; /etc/profile.d/idle-users.sh; chmod +x /etc/profile.d/idle-users.sh</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>user/Enable_Password_Control</td>
<td>Enable password change control to root user</td>
<td>chage -M 20 root</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>user/Set_File_Permissions</td>
<td>Set file permissions of the root user</td>
<td>chown root:root; chmod og-rwx</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Disable_Lan_Hash_Value</td>
<td>Disable storing the hash of the password in the LAN Manager</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa&quot; /v NoLMHash  /t REG_DWORD /d 1 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>network/Network_Digitally_Sign_Communications</td>
<td>Set the SMB client for only communicating with an SMB server that performs SMB packet signing</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters&quot; /v RequireSecuritySignature  /t REG_DWORD /d 1 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>network/Prevent_Printing_Over_Http</td>
<td>Configure the system to the prevent printing over HTTP</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows NT\Printers&quot; /v DisableHTTPPrinting /t REG_DWORD /d 1 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>network/Enable_Cookie_Protection</td>
<td>Enable TCP SYN cookie protection</td>
<td>echo &quot;net.ipv4.tcp_syncookies = 1&quot; &gt; /etc/sysctl.d/50-net-stack.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Disable_IP_Source_Routing</td>
<td>Disable IP source routing</td>
<td>echo &quot;net.ipv4.conf.all.accept_source_route = 0&quot; &gt; /etc/sysctl.d/50-net-stack.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Disable_Redirect_Acceptance</td>
<td>Disable ICMP redirect acceptance</td>
<td>echo &quot;net.ipv4.conf.all.accept_redirects = 0&quot; &gt; /etc/sysctl.d/50-net-stack.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Ignore_ICMP</td>
<td>Enable ignoring the ICMP requests</td>
<td>echo &quot;net.ipv4.icmp_echo_ignore_all = 1&quot; &gt; /etc/sysctl.d/50-net-stack.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Ignore_Broadcast</td>
<td>Enable ignoring the broadcasts requests</td>
<td>echo &quot;net.ipv4.icmp_echo_ignore_broadcasts = 1&quot; &gt; /etc/sysctl.d/50-net-stack.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Force_SYN</td>
<td>Make sure new incoming TCP connections are SYN packets</td>
<td>iptables -A INPUT -p tcp ! --syn -m state --state NEW -j DROP</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Fragment_Drop</td>
<td>Drop the incoming packets with fragments</td>
<td>iptables -A INPUT -f -j DROP</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/XMAS_Drop</td>
<td>Drop the incoming malformed XMAS packets</td>
<td>iptables -A INPUT -p tcp --tcp-flags ALL ALL -j DROP</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Drop_Null</td>
<td>Drop the incoming malformed NULL packets</td>
<td>iptables -A INPUT -p tcp --tcp-flags ALL NONE -j DROP</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Set_Permissions_Network_Settings</td>
<td>Set permissions on network settings</td>
<td>chmod 02750 /bin/ping ; chmod 02750 /sbin/ifconfig</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Set_Permissions_Users</td>
<td>Set permissions on users</td>
<td>chmod 02750 /usr/bin/w ; chmod 02750 /usr/bin/who</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>network/Set_Permissions_System_Configuration</td>
<td>Set permissions on the system configuration</td>
<td>chmod 02750 /usr/bin/locate ; chmod 02750 /usr/bin/whereis</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>services/Prevent_Remote_Assistance</td>
<td>Prevent unsolicited offers of help to the system</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows NT\Terminal Services&quot; /v fAllowUnsolicited  /t REG_DWORD /d 0 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>services/NTFS_Update_Disable</td>
<td>Disable the NTFS updates for extra performance out of the disk volumes</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Control\Lsa&quot; /v RestrictAnonymous  /t REG_DWORD /d 1 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>services/Machine_Inactivity_15_Min</td>
<td>Set the screen saver at a maximum of 15 minutes</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System&quot; /v InactivityTimeoutSecs  /t REG_DWORD /d 0x00000384 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>services/IPSec_Exemptions_Limited</td>
<td>Configure the Windows to limit IPSec exemptions</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\IPSEC&quot; /v NoDefaultExempt  /t REG_DWORD /d 3 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>services/WinExplorer_Heap_Corruption_Disable</td>
<td>Disable the heap termination on corruption</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows NT\Terminal Services&quot; /v fAllowUnsolicited  /t REG_DWORD /d 0 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>services/Remote_Logfiles_Generate</td>
<td>Generate the log files on Remote Assistance</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows NT\Terminal Services&quot; /v LoggingEnabled /t REG_DWORD /d 1 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>services/SubSystem_Require_Case_Insensitivity</td>
<td>Require the case insensitivity restrictions for preventing the access of files or commands that must be restricted</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Kernel&quot; /v ObCaseInsensitive /t REG_DWORD /d 1 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>services/Safe_DLL_Search_Mode</td>
<td>Search the %systemroot% for the DLL before searching the current directory or the rest of the path</td>
<td>reg add &quot;HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager&quot; /v SafeDllSearchMode /t REG_DWORD /d 1 /f</td>
<td>Windows</td>
</tr>
<tr>
<td>services/Syslog_Service</td>
<td>Ensure syslog service is enabled and running</td>
<td>systemctl enable rsyslog ; systemctl start rsyslog</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>kernel/Logs_Restrict_Access</td>
<td>Restrict access to kernel logs</td>
<td>echo &quot;kernel.dmesg_restrict = 1&quot; &gt; /etc/sysctl.d/50-dmesg-restrict.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>kernel/Pointers_Restrict_Access</td>
<td>Restrict access to kernel pointers</td>
<td>echo &quot;kernel.kptr_restrict = 1&quot; &gt; /etc/sysctl.d/50-kptr-restrict.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>kernel/ExecShield_Protection</td>
<td>Enable the ExecShield protection</td>
<td>echo &quot;kernel.exec-shield = 2&quot; &gt; /etc/sysctl.d/50-exec-shield.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>kernel/Randomise_Memory</td>
<td>Randomise the memory space</td>
<td>echo &quot;kernel.randomize_va_space=2&quot; &gt; /etc/sysctl.d/50-rand-va-space.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>kernel/Set_Permissions_Firewall_File</td>
<td>Set permissions on the sensitive system files of firewall</td>
<td>chmod 0700 /etc/profile ; chmod 0700 /etc/hosts.allow ; chmod 0700 /etc/mtab ; chmod 0700 /etc/utmp ; chmod 0700 /var/adm/wtmp ; chmod 0700 /etc/syslog.pid</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>kernel/Set_Permissions_Kernel_File</td>
<td>Set permissions on the sensitive system files of kernel</td>
<td>chmod 0700 /etc/sysctl.conf ; chmod 0700 /etc/inittab</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>kernel/Set_Permissions_Privilege_Escalation</td>
<td>Set permissions of the privilege escalation</td>
<td>chmod 02750 /bin/su ; chmod 02750 /bin/sudo</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>filesystem/Link_Protection</td>
<td>Enable hard/soft link protection</td>
<td>echo &quot;fs.protected_hardlinks = 1&quot; &gt; /etc/sysctl.d/50-fs-hardening.conf ; echo &quot;fs.protected_symlinks = 1&quot; &gt;&gt; /etc/sysctl.d/50-fs-hardening.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>filesystem/Disable_Uncommon_FS</td>
<td>Disable uncommon filesystems</td>
<td>echo &quot;install cramfs /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install freevxfs /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install jffs2 /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install hfs /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install hfsplus /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install squashfs /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install udf /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install fat /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install vfat /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install nfs /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install nfsv3 /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf ; echo &quot;install gfs2 /bin/false&quot; &gt;&gt; /etc/modprobe.d/uncommon-fs.conf</td>
<td>GNU/Linux</td>
</tr>
<tr>
<td>other/SSH_Disable_Root</td>
<td>Disable the option to login directly as root via SSH, use sudo instead</td>
<td>echo &quot;PermitRootLogin no&quot; &gt;&gt; /etc/ssh/ssh_config</td>
<td>GNU/Linux</td>
</tr>
</tbody></table>