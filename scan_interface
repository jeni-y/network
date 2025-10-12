#include<stdio.h>           
#include<pcap.h>               
#include<stdlib.h>             

int main(){
    
    char err[PCAP_ERRBUF_SIZE];    // Buffer to hold error messages from pcap
    pcap_if_t *interface, *i;      // Pointers to network interface list
    int a = 0;                 

    // Get the list of available network interfaces
    if(pcap_findalldevs(&interface, err) == -1){
        printf("cant\n");          
        return -1;                 
    }

    printf("Interface are\n");    

    for(i = interface; i; i = i->next){
        printf("# %d : %s\n", ++a, i->name); 
    }

    printf("--------------------------------------------------------\n");

    pcap_freealldevs(interface);   // Free the memory allocated by pcap_findalldevs

    return 0;                      
}