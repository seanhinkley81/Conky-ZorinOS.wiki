# # Change Network Adapter

The network configuration on every computer is almost certainly going to be different. The default settings in this conky config was made for my laptop and may need to be adjusted for your laptop or desktop.

1. Open Conky.conf in your editor of choice ~/.conky/conky.conf
2. Open terminal
3. type 'ip add' without quotes

     a. look for your adapters name in my case it is wlo2

     b.  Output will look like this:
         ![terminal output](https://drive.google.com/file/d/1L9taz8kLCdEZ8f1Cm_LNOT94rgDqTbp_/view?usp=sharing)

4. in your editor find the network section in conky.conf line #69 
   note that there are 2 network adapters, enp0s25 and wlo2, enp0s25 is the wired adpater, and wlo2 is the wireless adapter. Highlight the 
   device you wish to update, and use the replace function (usually ctrl+h). And replace the adapter name with the one you found in terminal.
5. Save conky.conf, conky should auto restart. if not in terminal type 'killall conky' then 'conky -c ~./conky/conky.conf'


