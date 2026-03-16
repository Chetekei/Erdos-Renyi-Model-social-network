#implementation of Erdos renyi-model on social network
#import required modules
import networkx as nx
import matplotlib.pyplot as plt
import random

#distribution gragh for erdos renyi model
def distribution_graph(g):
    print(nx.degree(g))
    all_node_degree = list(dict(nx.degree(g)).values())

    unique_degree = list(set(all_node_degree))
    unique_degree.sort()
    node_with_degree = []
    for i in unique_degree:
        node_with_degree.append(all_node_degree.count(i))
    plt.plot(unique_degree, node_with_degree)
    plt.xlabel('Degree')
    plt.ylabel('Number of Nodes')
    plt.title('Degree Distribution of Erdos Renyi Graph')
    plt.show()

#Take N number of nodes from user
print("Enter the number of nodes in the graph:")
N = int(input())
#Take P probability value for edges
print("Enter the probability of edge creation (between 0 and 1):")
P = float(input())

#Create an empty graph
G = nx.Graph()
#Add N nodes to the graph
G.add_nodes_from(range(1, N + 1))
#add edges to the graph randomly
for i in G.nodes():
    for j in G.nodes():
        if i < j: 
            #Take random number R
            R: float = random.random()
            #check if R<P add the edge to the graph else do not add the edge
            if R < P:
                G.add_edge(i, j)

pos = nx.circular_layout(G)

#display the social network graph
nx.draw(G, pos, with_labels=1, node_color='lightblue', edge_color='gray')
plt.show()

#diplay the degree distribution graph
distribution_graph(G)# Erdos-Renyi-Model-social-network
